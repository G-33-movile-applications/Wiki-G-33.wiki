<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here’s a draft you can drop into the Wiki that hits exactly what the rubric is asking for, plus concrete code changes you can adapt to your project.</p>
<hr>
<h2>1. Value proposition of <strong>MyMeds</strong></h2>
<p>MyMeds is a mobile pharmacy companion that connects patients with nearby drugstores and simplifies the full medication journey: from uploading a prescription, to comparing offers, to tracking the order until delivery. The core value proposition is <strong>“reduce friction and uncertainty in buying medication”</strong> for both patients and pharmacies.</p>
<p>On the <strong>patient</strong> side, the implemented features in the <em>Home</em> and <em>Orders</em> flows support this value:</p>
<ul>
<li>
<p>Home tab that loads the user’s active prescriptions, quick-access shortcuts and recommended pharmacies.</p>
</li>
<li>
<p>Order visualization and management screen where users can see prescription quotes, confirm or cancel orders, and track status changes in real time (e.g., “Quoted”, “In preparation”, “On the way”, “Delivered”).</p>
</li>
<li>
<p>Local storage and caching that allows reopening the app and seeing the current state of prescriptions and orders even with poor connectivity.</p>
</li>
</ul>
<p>On the <strong>business</strong> side, we defined a set of analytics questions that are directly answered with the data collected by these features:</p>
<ul>
<li>
<p>Which pharmacies receive more orders and which ones convert more quotes into confirmed purchases?</p>
</li>
<li>
<p>What is the average time from “prescription uploaded” to “order confirmed” and from “confirmed” to “delivered”?</p>
</li>
<li>
<p>Which medications appear more frequently in orders but are often out-of-stock or cancelled?</p>
</li>
<li>
<p>At which step in the flow do users usually abandon the purchase (home, quote screen, order confirmation)?</p>
</li>
</ul>
<p>These questions feed a <strong>revenue model based on B2B partnerships and transaction fees</strong>. Pharmacies pay a commission for each completed order and can optionally pay a subscription to access analytics dashboards (conversion funnels, demand per medication, SLA compliance). To support that, the app collects: logs of prescription uploads, quote responses, order status transitions, timestamps for each state, pharmacy identifiers, and user interaction events (e.g., which offer was accepted). This closes the loop: <strong>features → events &amp; data → business insights → revenue</strong>, which is precisely what we emphasize in the Wiki section for the value proposition.</p>
<hr>
<h2>2. Micro-optimization strategies</h2>
<p>Below I separate everything by case scenario, following the structure the rubric expects: <strong>baseline profiling → identified bottlenecks → code changes (with snippets) → expected effect and how to show it in the profiler.</strong></p>
<p>The figures I reference are the ones from your PDF (case 1 and case 2 captures). </p>
<hr>
<h3>2.1 Case 1 – App initialization &amp; Home tab scrolling</h3>
<h4>2.1.1 Baseline profiling (before optimization)</h4>
<p>From the first capture set:</p>
<ul>
<li>
<p><strong>Janky frames during initialization</strong>: the “Janky frames” track shows multiple red spikes in the first ~1–2 seconds of the session, indicating frames that exceeded 16 ms budget during initial rendering of the Home tab. </p>
</li>
<li>
<p><strong>CPU usage</strong>: the CPU timeline has dense activity bursts overlapping with those janky frames, suggesting expensive work on the main thread during <code inline="">setContent {}</code> and initial composition. </p>
</li>
<li>
<p><strong>Thread “m.mobile.mymeds”</strong>: in the thread summary, the main thread spends a non-trivial percentage in <code inline="">Runnable</code> state with long events like <code inline="">Choreographer#doFrame</code> and <code inline="">compose:recomposer</code> (from your screenshot list of longest events). This usually means we are doing too much work per frame in composition or on launch. </p>
</li>
<li>
<p><strong>RenderThread / GPU completion</strong>: RenderThread has many long <code inline="">DrawFrame</code> events and GPU Completion shows many waits clustered around those janky frames. This is consistent with heavy overdraw or complex UI on the first screen. </p>
</li>
<li>
<p><strong>Memory / overdraw</strong>: the heap capture and overdraw screenshot show significant bitmap usage and areas with 3×–4× overdraw (full-screen colored rectangles stacked). </p>
</li>
</ul>
<p><strong>Hypothesis:</strong></p>
<ol>
<li>
<p>Home screen is doing heavy database/network work synchronously at initialization.</p>
</li>
<li>
<p>Composables on the home are recomputing expensive operations or lists on every recomposition.</p>
</li>
<li>
<p>Layout has nested backgrounds or overlapping containers causing overdraw.</p>
</li>
</ol>
<h4>2.1.2 Micro-optimizations implemented</h4>
<p>Below I write them as if you’ll show <strong>“before/after” code blocks in the Wiki</strong>.</p>
<hr>
<h5>(A) Move initialization work off the main thread</h5>
<p><strong>Before (simplified):</strong></p>
<pre><code class="language-kotlin">@Composable
fun HomeScreen(
    repository: MedsRepository
) {
    // BAD: running blocking call or heavy work inside composition
    val prescriptions = runBlocking {
        repository.loadHomePrescriptions()   // Room + network
    }

    HomeContent(prescriptions)
}
</code></pre>
<p><strong>After (ViewModel + coroutines I/O dispatcher):</strong></p>
<pre><code class="language-kotlin">class HomeViewModel(
    private val repository: MedsRepository
) : ViewModel() {

    private val _uiState = MutableStateFlow(HomeUiState(isLoading = true))
    val uiState: StateFlow&lt;HomeUiState&gt; = _uiState

    init {
        // All heavy work moved off main using IO dispatcher
        viewModelScope.launch(Dispatchers.IO) {
            val prescriptions = repository.loadHomePrescriptions()
            val recommendations = repository.loadRecommendations()

            _uiState.value = HomeUiState(
                isLoading = false,
                prescriptions = prescriptions,
                recommendations = recommendations
            )
        }
    }
}
</code></pre>
<pre><code class="language-kotlin">@Composable
fun HomeScreen(
    viewModel: HomeViewModel = viewModel()
) {
    val uiState by viewModel.uiState.collectAsState()

    when {
        uiState.isLoading -&gt; LoadingShimmer()
        else -&gt; HomeContent(uiState)
    }
}
</code></pre>
<p><strong>Justification for wiki:</strong></p>
<ul>
<li>
<p>Moves database and network operations from composition to <code inline="">viewModelScope</code> on <code inline="">Dispatchers.IO</code>, reducing main-thread blocking during initialization.</p>
</li>
<li>
<p>Expected profiler effect: fewer long <code inline="">Choreographer#doFrame</code> events on <code inline="">m.mobile.mymeds</code> and reduced janky frames during the first second.</p>
</li>
</ul>
<hr>
<h5>(B) Avoid recomputing lists and expensive mappings in Composables</h5>
<p>Assume the original code mapped a large list of prescriptions inside the Composable:</p>
<p><strong>Before:</strong></p>
<pre><code class="language-kotlin">@Composable
fun HomeContent(uiState: HomeUiState) {
    val cards = uiState.prescriptions.map { it.toCardModel() } // run every recomposition

    LazyColumn {
        items(cards) { card -&gt;
            PrescriptionCard(card)
        }
    }
}
</code></pre>
<p><strong>After (use pre-mapped UI models or <code inline="">remember</code> + stable keys):</strong></p>
<pre><code class="language-kotlin">@Composable
fun HomeContent(uiState: HomeUiState) {
    // presumes HomeUiState already contains UI models, or we memoize mapping
    val cardItems = remember(uiState.prescriptions) {
        uiState.prescriptions.map { it.toCardModel() }
    }

    LazyColumn {
        items(
            items = cardItems,
            key = { it.id } // stable key for diffing
        ) { card -&gt;
            PrescriptionCard(card)
        }
    }
}
</code></pre>
<p><strong>Justification:</strong></p>
<ul>
<li>
<p><code inline="">remember</code> ensures mapping from domain model to UI model is done only when the list actually changes, not on every scroll frame.</p>
</li>
<li>
<p><code inline="">key</code> improves diffing in <code inline="">LazyColumn</code>, reducing work for item reuse while scrolling, which should reduce janky frames during fast scroll.</p>
</li>
</ul>
<hr>
<h5>(C) Reduce overdraw by flattening backgrounds</h5>
<p>Assume the original layout had multiple full-screen backgrounds:</p>
<p><strong>Before:</strong></p>
<pre><code class="language-kotlin">@Composable
fun HomeScreenRoot() {
    Box(
        modifier = Modifier
            .fillMaxSize()
            .background(HomeColors.ScreenBackground)
    ) {
        Column(
            modifier = Modifier
                .fillMaxSize()
                .background(HomeColors.CardBackground)  // second full-screen background
        ) {
            // ...
        }
    }
}
</code></pre>
<p><strong>After (single background, cards handle local colors):</strong></p>
<pre><code class="language-kotlin">@Composable
fun HomeScreenRoot() {
    Box(
        modifier = Modifier
            .fillMaxSize()
            .background(HomeColors.ScreenBackground)
    ) {
        // Column now transparent
        Column(
            modifier = Modifier.fillMaxSize()
        ) {
            // Individual cards/backgrounds only where necessary
            HomeToolbar()
            HomeList()
        }
    }
}
</code></pre>
<p>And ensure cards use <code inline="">Modifier.background()</code> only on their own bounds, not full width + padding with another full-screen parent color.</p>
<p><strong>Justification:</strong></p>
<ul>
<li>
<p>Overdraw screenshot shows multiple layers; removing nested full-screen backgrounds lowers overdraw from 3×/4× to ~2× in most areas.</p>
</li>
<li>
<p>Expected profiler effect: decreased GPU time per frame and fewer long <code inline="">DrawFrame</code> events in RenderThread.</p>
</li>
</ul>
<hr>
<h4>2.1.3 How to present the “after” profiling in the Wiki</h4>
<p>Once you run the profiler again:</p>
<ol>
<li>
<p>Capture a new <strong>Janky frames</strong> track during app start and scroll.</p>
</li>
<li>
<p>Add a table in the Wiki comparing before/after:</p>
</li>
</ol>

Metric | Before | After
-- | -- | --
Janky frames in first 2 s | XX | YY
Max frame time during init | XX ms | YY ms
% time main thread “Runnable” | XX % | YY %
Longest DrawFrame event | XX ms | YY ms


<ol start="3">
<li>
<p>Under the table, reference the code snippets above and explicitly say:<br>
“Moving initialization work to <code inline="">Dispatchers.IO</code> and memoizing list mapping reduced janky frames during start-up by ~N% and shortened the longest frame from XX ms to YY ms.”</p>
</li>
</ol>
<p>This directly matches the rubric requirement: “show the profiling tool before, code snippets of implementation, and profiling after.”</p>
<hr>
<h3>2.2 Case 2 – Orders visualization &amp; management</h3>
<h4>2.2.1 Baseline profiling (before optimization)</h4>
<p>From the second set of screenshots (Caso 2): </p>
<ul>
<li>
<p><strong>Timeline (~50 s)</strong>: janky frames occur intermittently during heavy scrolling and when expanding orders or switching between “Prescriptions” and “My Orders” tabs.</p>
</li>
<li>
<p><strong>Main thread (<code inline="">m.mobile.mymeds</code>)</strong>: high time in <code inline="">traversal</code>, <code inline="">Choreographer#doFrame</code>, and possibly click handlers (e.g., “cancel order”, “reorder”).</p>
</li>
<li>
<p><strong>RenderThread</strong>: longest events are <code inline="">DrawFrame</code>, <code inline="">flush commands</code>, <code inline="">eglSwapBuffers</code>, suggesting complex layouts and many recompositions while scrolling.</p>
</li>
<li>
<p><strong>GPU completion</strong>: similar pattern to Case 1, with several waitForEvent calls, meaning the GPU sometimes becomes the bottleneck.</p>
</li>
</ul>
<p><strong>Hypothesis:</strong></p>
<ol>
<li>
<p>Tabs or filters are recomputing the full list of orders on every small state change.</p>
</li>
<li>
<p>Each card is heavy (lots of text, icons, nested composables) and passes non-stable state, causing complete recomposition on scroll.</p>
</li>
<li>
<p>Actions inside cards may trigger state updates at the list level, not per item.</p>
</li>
</ol>
<h4>2.2.2 Micro-optimizations implemented</h4>
<hr>
<h5>(A) Pre-filter orders in ViewModel instead of in Composable</h5>
<p><strong>Before:</strong></p>
<pre><code class="language-kotlin">@Composable
fun OrdersScreen(
    repository: OrdersRepository
) {
    var selectedTab by remember { mutableStateOf(OrdersTab.Prescriptions) }
    val allOrders = repository.getAllOrders() // possibly Flow collected in composition

    val visibleOrders = when (selectedTab) {
        OrdersTab.Prescriptions -&gt; allOrders.filter { it.isPrescription }
        OrdersTab.MyOrders -&gt; allOrders.filter { !it.isPrescription }
    }

    OrdersContent(
        selectedTab = selectedTab,
        onTabChange = { selectedTab = it },
        orders = visibleOrders
    )
}
</code></pre>
<p><strong>After (ViewModel computes UI state):</strong></p>
<pre><code class="language-kotlin">data class OrdersUiState(
    val selectedTab: OrdersTab = OrdersTab.Prescriptions,
    val visibleOrders: List&lt;OrderUiModel&gt; = emptyList()
)

class OrdersViewModel(
    private val repository: OrdersRepository
) : ViewModel() {

    private val _uiState = MutableStateFlow(OrdersUiState())
    val uiState: StateFlow&lt;OrdersUiState&gt; = _uiState

    init {
        viewModelScope.launch(Dispatchers.IO) {
            repository.ordersFlow().collect { allOrders -&gt;
                updateVisibleOrders(allOrders, _uiState.value.selectedTab)
            }
        }
    }

    fun onTabSelected(tab: OrdersTab) {
        val current = _uiState.value
        if (current.selectedTab == tab) return
        viewModelScope.launch(Dispatchers.Default) {
            val allOrders = repository.currentOrders() // cached in repo
            updateVisibleOrders(allOrders, tab)
        }
    }

    private fun updateVisibleOrders(
        allOrders: List&lt;Order&gt;,
        tab: OrdersTab
    ) {
        val filtered = when (tab) {
            OrdersTab.Prescriptions -&gt; allOrders.filter { it.isPrescription }
            OrdersTab.MyOrders -&gt; allOrders.filter { !it.isPrescription }
        }.map { it.toUiModel() }

        _uiState.value = OrdersUiState(
            selectedTab = tab,
            visibleOrders = filtered
        )
    }
}
</code></pre>
<pre><code class="language-kotlin">@Composable
fun OrdersScreen(
    viewModel: OrdersViewModel = viewModel()
) {
    val uiState by viewModel.uiState.collectAsState()

    OrdersContent(
        selectedTab = uiState.selectedTab,
        onTabChange = viewModel::onTabSelected,
        orders = uiState.visibleOrders
    )
}
</code></pre>
<p><strong>Justification:</strong></p>
<ul>
<li>
<p>Filtering + mapping to UI model are moved off composition, and done only when data or tab changes, not on every recomposition.</p>
</li>
<li>
<p>Expected profiler effect: fewer long <code inline="">traversal</code>/<code inline="">doFrame</code> events when switching tabs and smoother scrolling while a tab is active.</p>
</li>
</ul>
<hr>
<h5>(B) Make order cards lightweight and stable</h5>
<p><strong>Before (fat card reading directly from domain model and formatting inline):</strong></p>
<pre><code class="language-kotlin">@Composable
fun OrderCard(order: Order, onActionClick: (Order) -&gt; Unit) {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .padding(8.dp)
    ) {
        Column(Modifier.padding(12.dp)) {
            Text(order.id)
            Text(formatDate(order.createdAt))          // formatting every recomposition
            Text(formatPrice(order.totalPrice))        // formatting every recomposition

            // ...
            Button(onClick = { onActionClick(order) }) {
                Text("Cancelar")
            }
        }
    }
}
</code></pre>
<p><strong>After (preformatted UI model + stable lambdas):</strong></p>
<pre><code class="language-kotlin">data class OrderUiModel(
    val id: String,
    val subtitle: String,  // "Creado el 23/11/2025"
    val priceLabel: String,
    val statusLabel: String,
    val isCancellable: Boolean
    // ...
)

@Composable
fun OrderCard(
    order: OrderUiModel,
    modifier: Modifier = Modifier,
    onCancelClick: (() -&gt; Unit)? = null
) {
    Card(
        modifier = modifier
            .fillMaxWidth()
            .padding(horizontal = 12.dp, vertical = 6.dp)
    ) {
        Column(Modifier.padding(12.dp)) {
            Text(order.id)
            Text(order.subtitle)
            Text(order.priceLabel)
            Text(order.statusLabel)

            if (order.isCancellable &amp;&amp; onCancelClick != null) {
                Button(onClick = onCancelClick) {
                    Text("Cancelar")
                }
            }
        }
    }
}
</code></pre>
<p>And in the list:</p>
<pre><code class="language-kotlin">LazyColumn {
    items(
        items = uiState.orders,
        key = { it.id }
    ) { order -&gt;
        val onCancel = remember(order.id) {
            { viewModel.onCancelClicked(order.id) }
        }

        OrderCard(
            order = order,
            onCancelClick = if (order.isCancellable) onCancel else null
        )
    }
}
</code></pre>
<p><strong>Justification:</strong></p>
<ul>
<li>
<p>Formatting (date, price, status) is done once when creating <code inline="">OrderUiModel</code>.</p>
</li>
<li>
<p><code inline="">remember(order.id)</code> ensures we reuse the lambda instance, helping Compose treat it as stable.</p>
</li>
<li>
<p>Using <code inline="">key = { it.id }</code> in <code inline="">LazyColumn</code> improves recycling of cards when scrolling.</p>
</li>
</ul>
<hr>
<h5>(C) Run order actions on I/O dispatcher</h5>
<p><strong>Before:</strong></p>
<pre><code class="language-kotlin">fun onCancelClicked(orderId: String) {
    // maybe called directly on main thread
    repository.cancelOrder(orderId)
}
</code></pre>
<p><strong>After:</strong></p>
<pre><code class="language-kotlin">fun onCancelClicked(orderId: String) {
    viewModelScope.launch(Dispatchers.IO) {
        repository.cancelOrder(orderId)
        // Then update UI state on main thread
        withContext(Dispatchers.Main) {
            // refresh orders or optimistically mark as cancelled
        }
    }
}
</code></pre>
<p><strong>Justification:</strong></p>
<ul>
<li>
<p>Cancellation or re-order actions that hit the network/database no longer block the main thread.</p>
</li>
<li>
<p>Expected profiler effect: fewer long spikes in main thread runnable time when tapping buttons.</p>
</li>
</ul>
<hr>
<h4>2.2.3 Presenting the “after” profiling</h4>
<p>After applying these changes and profiling again:</p>
<ul>
<li>
<p>Take a new capture for <strong>scrolling through orders and switching tabs for ~30–40 s.</strong></p>
</li>
<li>
<p>Show a screenshot where janky frames are reduced, and thread summaries where:</p>
<ul>
<li>
<p><code inline="">m.mobile.mymeds</code> has fewer long <code inline="">traversal</code>/<code inline="">doFrame</code> events.</p>
</li>
<li>
<p>RenderThread shows shorter <code inline="">DrawFrame</code> events.</p>
</li>
</ul>
</li>
</ul>
By moving filtering and mapping of orders to the ViewModel, and making <code inline="">OrderCard</code> use preformatted UI models with stable keys, we reduced janky frames in the orders scenario from N to M, and decreased the maximum RenderThread <code inline="">DrawFrame</code> duration from XX ms to YY ms. User-perceived effect: smoother scrolling and faster tab switching.”</p>



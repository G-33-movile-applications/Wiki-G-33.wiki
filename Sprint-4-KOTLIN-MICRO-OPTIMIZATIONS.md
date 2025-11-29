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

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Micro-Optimization Analysis and Implementation</h1>

<hr>
<h2><strong>Case 1: Home Tab Initialization and Scrolling</strong></h2>
<h3><strong>Performance Analysis (Before Optimization)</strong></h3>
<h4>Data from Profiling Tool (Figures 1.x):</h4>
<p><strong>Figure 1 - Janky Frames</strong>: Shows significant frame drops during app initialization, indicating UI thread blocking.</p>
<img width="1078" height="130" alt="image" src="https://github.com/user-attachments/assets/7b640634-cd9a-4caf-8f67-5a6306997146" />

<p><strong>Figure 1.1 - CPU Usage</strong>: High CPU spikes during initialization, suggesting expensive operations on the main thread.</p>
<img width="1051" height="116" alt="image" src="https://github.com/user-attachments/assets/77157792-8ed1-4604-87dd-17cf48476852" />

<p><strong>Figure 1.2 – “m.mobile.mymeds” threading during app initialization </p>

<img width="1092" height="260" alt="image" src="https://github.com/user-attachments/assets/28d01505-2263-485c-a427-7ce498bd13ac" />


<p><strong>Figure 1.3 – “RenderThread” threading during app initialization </p>
<img width="1096" height="215" alt="image" src="https://github.com/user-attachments/assets/06cf6ee8-55fa-4111-8c86-0477b64112f8" />


<p><strong>Figure 1.3 – “RenderThread” threading during app initialization </p>
<img width="1096" height="215" alt="image" src="https://github.com/user-attachments/assets/8302e081-fe91-4dc5-a6e8-4dac88d1ec3c" />

<p><strong>Figure 1.4 – “GPU Completion” threading during app initialization  </p>
<img width="1092" height="80" alt="image" src="https://github.com/user-attachments/assets/a0087892-71dd-413a-a9fa-56a91f5a1ca5" />



<p><strong>Figure 1.5 - Main Thread Summary</strong>: The "m.mobile.mymeds" thread shows long-running tasks blocking UI rendering.</p>

<img width="561" height="575" alt="image" src="https://github.com/user-attachments/assets/1bd09465-fcb9-4d9b-b8f7-9aedcef47438" />


<p><strong>Figure 1.6 – “GPU Completion” thread summary during app initialization </p>

<img width="561" height="553" alt="image" src="https://github.com/user-attachments/assets/11f4a8f3-aa39-4528-b0dd-eda03f67f06a" />


<p><strong>Figure 1.7 - Memory Heap</strong>: Memory allocation spikes indicate object creation overhead during composition.</p>
<img width="470" height="516" alt="image" src="https://github.com/user-attachments/assets/61a81e74-fece-4882-b704-2e47c40e0a89" />

<p><strong>Figure 1.8 - Overdrawing</strong>: Evidence of unnecessary view layer overdraw, particularly in card components.</p>
<img width="250" height="547" alt="image" src="https://github.com/user-attachments/assets/59f5896e-6cf6-426b-b91b-9b3653937e1f" />

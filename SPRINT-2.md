# Implemented Bussines Questions

## Kotlin:
### Type 1 – Failed Login Attempts by Device Type and OS Version

Answer:
Using Firebase Authentication analytics, the app can log each failed login attempt together with device metadata (Android version, manufacturer, and model).
These events are stored in Firestore under a “login_attempts” collection. By analyzing this data daily, we can identify if a specific OS version (e.g., Android 13) or device type causes more login issues.

This data can later be visualized in the dashboard module, showing a chart with the percentage of failed logins segmented by OS/device.
Understanding these differences helps improve accessibility and user experience, for instance, by optimizing authentication flows or fixing compatibility bugs.

### Type 1 – Daily Active Users and Session Duration

Answer:
The app records when users open and close the app through lifecycle events in HomeActivity and ProfileActivity.
Each session start and end time is stored in Firestore under a “user_sessions” collection.

By calculating the duration between both timestamps, the system determines how long users stay active in a single session.
Aggregating this data daily allows monitoring of engagement trends — for example, how often patients check medicine availability or use delivery features.
These insights can later be presented in a dashboard for the development team to improve retention and usability.

### Type 3 – Factors Influencing Delivery vs. Pickup Choice

Answer:
This analysis focuses on how patients use the “Pedidos” (orders) feature — whether they choose home delivery or pickup at a pharmacy.

The app’s Profile screen records each user’s preferred mode (stored as part of their account preferences), while the Home and Prescription views record actual order behavior.
By comparing these records, we can identify key factors such as:

Distance to pharmacy (from the Map view),

Medicine availability (from Prescriptions module),

and patient profile data (from Profile view).

This information helps determine whether convenience, location, or stock availability drives the user’s decision, providing valuable insights for optimizing logistics and pharmacy services.

### Type 4 – Patterns in Frequently Requested Medicines

Answer:
The Prescription module stores all uploaded and requested medicines in Firestore with timestamps and location data.
By analyzing these entries, we can identify patterns such as:

Most requested medicines (e.g., for chronic conditions like hypertension or diabetes),

Peak request times (morning, afternoon, night),

and Geographic trends (pharmacies with highest demand).

This data supports stock management by helping pharmacies predict which medicines are needed and when.
These insights could be visualized in a dashboard showing top medicines and their temporal or spatial trends.

### Type 5 – Areas with Highest Concentration of Pharmacy Visits

Answer:
Each pedido (order) is linked to a specific pharmacy location through its latitude and longitude.
By grouping all orders based on coordinates, we can calculate density clusters of pharmacy visits.

Implementing a heat map in the Map view (Google Maps API) allows us to visualize which areas of Bogotá have the highest concentration of visits.
Areas highlighted in red indicate more pedidos or higher demand.

This feature helps EPS partners identify high-demand zones, optimize inventory distribution, and plan potential new branches or delivery routes.
The calculation can be done by aggregating all coordinates within a defined geographic radius and representing them as intensity values on the map.
# Analitycs Pipeline

<img width="1011" height="567" alt="imagen" src="https://github.com/user-attachments/assets/d4e1269f-4547-45a0-8f35-42693f185c71" />


---

## 1. Data Source (MyMeds App – Firebase)

The **MyMeds mobile app** generates raw data directly into Firebase.
Data includes:

* **Users**.
* **Prescription authorizations**.
* **Delivery requests** .
* **Distribution points**.
* **Medication**
* **App usage**

---

## 2. Ingestion & Integration Layer (Firebase REST API)

* Data is pulled from Firebase using the **Firebase REST API** .
* This layer normalizes incoming app events and delivers them into the storage layer in a consistent format (timestamps, user IDs, event types, payload).

---

## 3. Storage Layer (Firebase Firestore – NoSQL Database)

* Data is stored in **Firebase Firestore** collections.

  * `users`
  * `authorizations` 
  * `deliveries` 
  * `distribution_points` 

---

## 4. Processing / Computation Layer (Power BI Extract & Transform)

* Power BI  extracts data from Firestore and performs transformations:

  * Clean and join user, orders and authorization data.
  * Aggregate delivery requests by user/region/time window.
  * Compute metrics: time-to-claim, last-claim timestamp, delivery vs pickup ratios.
  * Derive stock and expiry summaries per pharmacy.
---

## 5. Presentation Layer (Power BI Dashboards)

* Final insights are delivered with **Power BI dashboards** for stakeholders. Example visuals:

  * **Interactive map** showing distribution points and stock status.
  * **Time series / bar charts** for delivery requests, claims, and refill patterns.
  * **KPIs**: number of active users, avg. delivery time, % delivery vs pickup, prescriptions expiring soon.
  * **User-level reports**: total medicines requested, last claim date, preferred pickup method.

---


# Architectural Desing
## Arquitectural styles and patterns Implemented

<img width="480" height="1022" alt="Arquitectural Style" src="https://github.com/user-attachments/assets/a36ff628-d183-4619-9e2c-82d010847548" />

### Layer Arquitecture

Layer | Description
-- | --
Presentation Layer | Implemented with Flutter and Kotlin, it provides the user interface and handles all interactions.
Domain Layer | Contains ViewModels and business logic.
Data Layer | Responsible for data persistence and retrieval via repositories, connecting through the API Gateway to Firebase services.
Integration Layer | Uses an API Gateway to centralize communication between the mobile app and backend services (Firebase Functions, Firestore, Auth, etc.).
Analytics Layer | Extracts and transforms data using Google Looker for business intelligence and visualization.

The system follows a layered architecture combined with an event-driven communication model and an API Gateway for backend interaction.
This structure allows scalability, maintainability, and clear separation of concerns between UI, business logic, and data access.

### MVVM Pattern
The app follows the Model–View–ViewModel (MVVM) pattern to separate UI from business logic:
* Model: Represents data structures such as users, medicaments, and pharmacies.
* View: Composed of Flutter widgets and Kotlin views that display state reactively.
* ViewModel: Acts as the intermediary, binding UI events to data logic and repositories.
#### Rationale:
* Improved testability (logic separated from UI).
* Reactive updates to the interface when data changes.
* Cleaner state management using providers

### Api Gate way
All external communication from the Flutter app passes through an API Gateway, which routes requests to the appropriate Firebase services or backend endpoints.

#### Rationale:
* Centralized control over authentication, routing, and rate limiting.
* Easier to secure and monitor the communication flow.
* Decouples the app from direct database access, improving maintainability.

### Event-Driven Backend
The backend uses event-driven principles, primarily through Firebase triggers or Pub/Sub topics.
Whenever a data change occurs (e.g., new prescription created or medication updated), events propagate through the system automatically.

#### Rationale:
* Enables asynchronous communication between components.
* Supports real-time updates to the frontend without manual refresh.
* Improves scalability by decoupling services.

## Desging Patterns Implemented 
<img width="1080" height="1214" alt="Pattern arquitecture" src="https://github.com/user-attachments/assets/0d44862a-d4fa-4bc2-9606-625e60b7f6e4" />

### Repository Pattern

Each entity (User, Medicament, Pharmacy, etc.) has its own repository responsible for CRUD operations and communication with the data source.
#### Rationale:
* Abstracts data access logic.
* Facilitates testing and mocking of data layers.
* Supports multiple data sources (local cache, Firebase, REST APIs) with minimal UI changes.
### Singleton Pattern
A single ActiveUserSession instance manages the logged-in user’s data and context throughout the application.
#### Rationale:
* Ensures a single global point of access to session data.
* Prevents inconsistencies or duplicate session states.
* Simplifies access to user-related information across all layers.

### Observer Pattern
Implemented naturally in Flutter through state management tools (such as ChangeNotifier, ValueNotifier, etc.), allowing widgets and views to react automatically to state or data changes.
#### Rationale:
* Promotes reactive UI updates.
* Eliminates manual UI refreshes.
* Provides a robust mechanism for decoupled communication between data sources and the interface.

### Façade Pattern
The Facade layer centralizes the access to repositories and exposes simple, unified methods to the ViewModel and Model.
#### Rationale:
* Reduces complexity by hiding multiple repository interactions.
* Creates a clear contract between the ViewModel and the data logic.
* Facilitates maintenance by decoupling the UI from underlying implementations.

### Factory Pattern
Used in the creation of Medicament objects, since there are multiple types (e.g., tablets, syrups, injectables).
The Factory ensures that the correct subclass or configuration is created dynamically.

#### Rationale:
* Promotes extensibility for new medicament types.
* Centralizes object creation logic.
* Simplifies code and avoids repetitive conditionals in other layers.

## Tactics
### Modifiability & Maintainability
- Goal: Make the application easy to modify, extend, and maintain over time.

#### Tactics
1. Apply MVVM + Repository + Facade to decouple the UI from business logic and data access layers.
1. Use Dependency Injection (DI) with tools like get_it, riverpod, or provider to easily swap implementations.
1. Define clear interfaces for repositories and services (e.g., IUserRepository, IMedicamentRepository), allowing for easier mocking and testing.
1. Feature modularization: split the app into functional modules (auth, medicaments, orders, profile).
1. Leverage the Facade pattern to orchestrate repositories and shield the ViewModel from internal details.
1. Separate business logic into reusable services to minimize cross-dependencies.

### Scalability

- Goal: Support increasing numbers of users and transactions without performance degradation.

#### Tactics: 

1. Logically separate Firestore collections by entity or client type to improve query performance.
1. Leverage Pub/Sub or Cloud Messaging for event-driven and distributed processing.
1. Implement pagination and lazy loading for large data lists to avoid over-fetching.
1. Optimize indexes and queries in Firebase to reduce latency and improve throughput.
1. Monitor scalability metrics via Firebase Performance and Google Looker dashboards to detect bottlenecks early.


# Implemented Functionalitites

| #  | Feature | Description |
|----|---------|-------------|
| 1  | **Login** | Allows users to access the application using their registered credentials. |
| 2  | **User Registration** | Process for creating new accounts by providing the required personal information. |
| 3  | **Profile Management** | View and edit personal and contact information. |
| 4  | **Authorizations** | Manage and verify medical authorizations required for certain acces to medicines. |
| 5  | **Home Delivery Request** | Request the delivery of medicines or supplies to a registered address. |
| 6  | **Distribution Points Visualization** | Interactive map or list showing available distribution points and their updated status. |

# Implemented Features

## Sensor-Based Functionality: GPS for Pharmacy Locator

**Implemented in:** `MapScreen`  
**Uses:** Device's GPS sensor via `Geolocator` package

**Features:**
- Requests location permissions  
- Gets real-time user location  
- Shows nearby pharmacies within 5km radius  
- Calculates distances using Haversine formula  
- Updates markers automatically  
- Includes recenter button for quick navigation  

## Analytics Pipeline: Delivery vs Pickup Analysis

**Implemented in:** `DeliveryAnalyticsScreen`

**Features:**
- Visualizes delivery vs pickup preferences  
- Shows monthly trends in a bar chart  
- Calculates percentages for each delivery method  
- Supports date range filtering  
- Real-time data updates from Firestore  

## Context-Aware Functionality: Smart Delivery Timing

**Implemented in:** `MapScreen`
**Features**
- Time of day  
- User's location  
- Pharmacy operating hours  
- Historical delivery patterns 

## Smart Features: Location-Based Services

**Implemented in:** `MapScreen`

**Features:**
- Auto-sorts pharmacies by proximity  
- Shows only relevant nearby locations (within 5km)  
- Updates in real-time as user moves  
- Provides distance-aware pharmacy recommendations  


## Smart Features: Location-Based Services

**Implemented in:** `MapScreen`

**Features:**
- Auto-sorts pharmacies by proximity  
- Shows only relevant nearby locations (within 5km)  
- Updates in real-time as user moves  
- Provides distance-aware pharmacy recommendations  



## User Authentication: Secure Login System

**Implemented in:** `LoginScreen`

**Features:**
- Email/password authentication  
- Form validation  
- Error handling  
- Secure password storage  
- "Remember me" functionality  
- Password recovery option  
- Registration flow  



## External Services: Google Maps Integration

**Implemented in:** `MapScreen`

**Features:**
- Google Maps API integration  
- Custom markers for pharmacies  
- Interactive map controls  
- Location search  
- Distance calculation  
- Real-time updates from Firestore backend  
- Custom info windows for pharmacy details  

# Ethics video
[Youtube video](https://youtu.be/fs2csGs4cqw)


 
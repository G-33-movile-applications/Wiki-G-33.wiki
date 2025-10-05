# Implemented Bussines Questions

### Type 1 – Daily Active Users and Session Duration  
**Answer:**  
User activity data is captured through lifecycle events triggered in the `HomeActivity` and `ProfileActivity` screens. Each session’s start and end timestamps are stored in Firestore under the `user_sessions` collection.  

By calculating the duration between these timestamps, the system determines how long users stay active during a single session. Aggregating this data on a daily basis allows monitoring of engagement trends — for example, how frequently patients check medicine availability or use delivery features.  

This information will be visualized in a **Looker dashboard**, providing insights for the development team to improve retention and overall app usability.  

---
### Type 2 -Most used option by the user when claiming his medicine
**Answer**
We answered this by analyzing the pedidos collection in Firestore (synced into BigQuery).
Each order (pedido) contains a field that specifies whether the medicine was delivered to the user’s home or picked up in a pharmacy (entregaEnTienda or delivery flag).

By aggregating this field, we were able to determine the relative distribution of delivery vs. pickup across all orders.


**If Delivery dominates:** Pharmacies and logistics partners need to strengthen last-mile delivery operations (inventory synchronization, driver availability, delivery windows).


**If Pickup dominates:** Focus on pharmacy in-store experience (shorter queues, stock availability, faster claim process).

We made an in-app dashboard as funtionality

---

### Type 3 – Factors Influencing Delivery vs. Pickup Choice  
**Answer:**  
This analysis focuses on how patients interact with the **Pedidos (orders)** feature — specifically whether they choose **home delivery** or **in-store pickup**.  

The user’s preferred mode of delivery is recorded in their profile settings, while actual order behavior is stored in the `pedidos` collection. By comparing these data points, Looker can help identify the main drivers behind each user’s choice, such as:  

- **Distance to pharmacy** (from `puntos_fisicos` and the Map view)  
- **Medicine availability** (from `prescripciones` and `medicamentos` data)  
- **Patient profile** (demographics and preferences from the Profile view)  

These insights help determine whether **convenience**, **location**, or **stock availability** most influence patient decisions, allowing optimization of logistics and pharmacy service offerings.  

---

### Type 4 – Patterns in Frequently Requested Medicines  
**Answer:**  
The Prescription module stores all uploaded and requested medicines in Firestore, including timestamps and pharmacy location data.  

By analyzing these records in BigQuery and visualizing them in Looker, we can uncover patterns such as:  
- The **most requested medicines** (e.g., for chronic treatments like hypertension or diabetes)  
- **Peak request hours** (morning, afternoon, or night)  
- **Geographic trends** (pharmacies or areas with higher demand)  

These insights support **pharmacy inventory planning**, helping forecast demand and optimize stock levels. Looker dashboards can display the top medicines and their trends over time or across locations.  

---

### Type 5 – Areas with the Highest Concentration of Pharmacy Visits  
**Answer:**  
Each `pedido` (order) references a pharmacy location via latitude and longitude stored in the `puntos_fisicos` collection. By grouping all orders by coordinates, we can identify **density clusters** that represent high concentrations of visits.  

A **heat map visualization** in Looker (or within the app using the Google Maps API) can highlight zones with greater pharmacy activity — for instance, red areas indicating high volumes of pedidos.  

This analysis enables **EPS partners** to detect high-demand regions, optimize logistics, adjust stock distribution, and plan potential new pharmacy branches or delivery routes.  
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


 
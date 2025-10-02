# Implemented Bussines Questions
Type 2: 
1. How many medicines does a user request through the app?
2. How long ago was the last time the user claimed their medications?
3. What is the most used option by the user when claiming his medicine? Delivery or pickup?
4. How many prespricptions expire by user?
Type 4:
1. What times of the month do most patients request refills, and how could partner pharmacies use this information to optimize their promotions or inventory?
2. What patterns can be identified in the most frequently requested medicines, and how could this information help pharmacies improve their stock planning?

# Analitycs Pipeline
<img width="1840" height="226" alt="Pipeline" src="https://github.com/user-attachments/assets/dc55f7c3-6284-4a77-ab7b-a2edca0a639f" />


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

  * `users` → patient profile and authentication metadata.
  * `authorizations` → prescription files, NFC-scan records, approval status, expiry_date.
  * `deliveries` → delivery requests, order_type (delivery/pickup), status, timestamps.
  * `distribution_points` → pharmacy_id, location (lat/lon), current_stock, last_update.
  * `events` (optional) → raw event log for auditing and streaming.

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

# Implemented Functionalitites

| #  | Feature | Description |
|----|---------|-------------|
| 1  | **Login** | Allows users to access the application using their registered credentials. |
| 2  | **User Registration** | Process for creating new accounts by providing the required personal information. |
| 3  | **Profile Management** | View and edit personal and contact information. |
| 4  | **Authorizations** | Manage and verify medical authorizations required for certain acces to medicines. |
| 5  | **Home Delivery Request** | Request the delivery of medicines or supplies to a registered address. |
| 6  | **Distribution Points Visualization** | Interactive map or list showing available distribution points and their updated status. |
 
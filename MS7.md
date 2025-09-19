# MS7 – Detailed Description

## 1. Value Proposition

Our application **My Meds** addresses the problem of long waiting lines and the lack of real-time information regarding the availability of medicines at EPS-affiliated pharmacies.

Unlike existing solutions, our app integrates both **smart features** and **CAS features** that generate value for users:

### Smart Features – Value Generation
- **Real-time inventory checking** ensures that patients only travel when medicines are confirmed in stock, saving time and avoiding wasted trips.  
- **Online ordering with pickup/delivery options** reduces waiting times and offers flexibility for users with mobility issues or busy schedules.  
- **Personalized alerts** (medicine intake reminders, restock notifications) support treatment adherence and continuity.  
- **Alternative medicine suggestions** prevent treatment interruptions by guiding patients to authorized substitutes when stock is unavailable.  

### CAS Features – Value Generation
- **Location-aware pharmacy search** (GPS integration) helps patients find the nearest available stock quickly, avoiding unnecessary travel.  
- **Push notifications** keep patients updated about stock changes, ready orders, or delivery status, improving trust and engagement.  
- **Prescription photo upload with secure storage** reduces paperwork, ensures compliance with health data regulations, and increases convenience.  
- **Accessibility options** (large fonts, high-contrast mode, simple navigation) make the app inclusive for seniors and patients with visual limitations.  

Together, these features deliver value by combining **speed, security, convenience, and accessibility**, differentiating *My Meds* from traditional EPS systems and generic pharmacy apps.

---

## 2. UI/UX Design Applied to Native Prototype

Building on our initial MS6 design, we have now applied the concepts to the **native Kotlin prototype**, ensuring that the app is visually consistent, user-friendly, and inclusive.

### (i) Colour Palette & Rationale
- **#9FB3DF (Soft Blue):** conveys trust and safety.  
- **#9EC6F3 (Light Blue):** adds freshness and modernity.  
- **#BDDDE4 (Blue-Green):** associated with calm and wellness.  
- **#FFF1D5 (Warm Beige):** creates warmth and approachability.  

**Rationale:** This palette ensures accessibility, readability, and a healthcare-friendly identity.

### (ii) Fonts
- **Titles:** Poetsen One – bold and clear for section headers.  
- **Secondary text:** Balsamiq Sans – simple, friendly, and easy to read in smaller sizes.  

### (iii) Icons & Images
- **Icons:** Material Icons library for universal recognition.  
- **Images:** Minimalist illustrations with healthcare themes, used sparingly to reduce cognitive load.  

### (iv) UI Prototype & (v) Navigational Patterns
- **Bottom navigation bar** for main sections: *Home (availability)*, *Prescriptions*, *Orders*, *Profile*.  
- **Floating action button** for quick actions (e.g., “Upload Prescription”).  
- **Swipe navigation** between availability results (map ↔ list).  
- **Consistency across views** for predictability and ease of use.  

### (vi) Implemented Native Views

The following views have been implemented in the native Kotlin prototype, applying the defined UI/UX design system:

1. **Medical_Login** – secure login screen for EPS users.  
2. **Medical_Register** – registration form for new patients.  
3. **Medical_Main** – main dashboard with quick access to core features.  
4. **Medical_User_Profile** – user profile management, including personal info and accessibility settings.  
5. **Medical_Locations_Map** – map view showing nearby EPS pharmacies with real-time stock availability.  
6. **Medical_File_Upload** – prescription upload feature with camera/gallery support.  
7. **Medical_Store_Inventory** – detailed inventory view for a selected pharmacy branch.  
8. **Prescription_History** – timeline of uploaded prescriptions with status and dates.  
9. **Delivery_Request** – interface to schedule home deliveries.  
10. **Prescription_Detail** – expanded view showing medicine details, dosage, and EPS validation.  
11. **Medicines_Inventory** – list view showing medicine stock, availability, and alternatives.  


## 3. Navigable mockups
[Navigable mockups](https://www.figma.com/proto/VpXzSwzsIEA3VW3w8l3Eqe/Mobile-App-Prototype?node-id=80-582&t=5KX8MClY6PZTHnNW-1&scaling=min-zoom&content-scaling=fixed&page-id=80%3A572)

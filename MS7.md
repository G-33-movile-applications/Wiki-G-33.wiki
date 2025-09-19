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


1. **Login & Registration View** – authentication with profile setup.  
2. **Medicine Availability View** – map and list results with real-time updates.  
3. **Prescription Upload View** – take/upload photo with EPS authorization.  
4. **Prescription History View** – timeline of medicines with dates and statuses.  
5. **Order Tracking View** – shows request status: pending, confirmed, ready, delivered.  
6. **Profile & Settings View** – user info, accessibility options, notifications.  

---

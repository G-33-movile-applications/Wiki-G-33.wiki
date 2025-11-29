# Value proposition

MyMeds is a mobile pharmacy companion that connects patients with nearby drugstores and simplifies the full medication journey: from uploading a prescription, to comparing offers, to tracking the order until delivery. The core value proposition is “reduce friction and uncertainty in buying medication” for both patients and pharmacies.

On the patient side, the implemented features in the Home and Orders flows support this value:

Home tab that loads the user’s active prescriptions, quick-access shortcuts and recommended pharmacies.

Order visualization and management screen where users can see prescription quotes, confirm or cancel orders, and track status changes in real time (e.g., “Quoted”, “In preparation”, “On the way”, “Delivered”).

Local storage and caching that allows reopening the app and seeing the current state of prescriptions and orders even with poor connectivity.

On the business side, we defined a set of analytics questions that are directly answered with the data collected by these features:

Which pharmacies receive more orders and which ones convert more quotes into confirmed purchases?

What is the average time from “prescription uploaded” to “order confirmed” and from “confirmed” to “delivered”?

Which medications appear more frequently in orders but are often out-of-stock or cancelled?

At which step in the flow do users usually abandon the purchase (home, quote screen, order confirmation)?

These questions feed a revenue model based on B2B partnerships and transaction fees. Pharmacies pay a commission for each completed order and can optionally pay a subscription to access analytics dashboards (conversion funnels, demand per medication, SLA compliance). To support that, the app collects: logs of prescription uploads, quote responses, order status transitions, timestamps for each state, pharmacy identifiers, and user interaction events (e.g., which offer was accepted). This closes the loop: features → events & data → business insights → revenue, which is precisely what we emphasize in the Wiki section for the value proposition.

# Micro-optimization strategies

# Implemented new views

# Implemented Functionalities
## Sprint 2
## Sprint 3
## Sprint 4
# Implemented Bussiness questions

# Implemented Strategies
## Eventual Connectivity
## Local Storage 
## Multithreading
## Caching


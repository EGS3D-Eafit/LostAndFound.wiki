📦 Deliverables

Deliverable 1:

1. Introduction

1.1.Product Perspective
Lost&Found is a standalone web-based and mobile-first platform designed to improve orientation on the EAFIT campus. It works independently but interacts with camera APIs and device GPS.
* System Interfaces: Web browser + optional mobile app.
* User Interfaces: Login, campus map, AR view, search bar.
* Hardware: Smartphones, laptops with camera + GPS.
* Backend: Django (Python) with SQLite (dev) / PostgreSQL (prod).
* Frontend: Bootstrap + JavaScript + WebAR libraries.
* Communication: HTTPS + WebSockets (for real-time navigation).

1.2 Product Functions
* Create an account and log in.
* Search for campus destinations.
* View maps and routes.
* Activate AR navigation mode.
* Save frequent places.

1.3 User Characteristics
The target group for lost and found is:
* Students (new or returning) with smartphone or laptop access.
* Visitors unfamiliar with campus structure.
* Staff who need efficient navigation.

1.4 Limitations
* Requires stable GPS signal (outdoor/indoor coverage varies).
* Works only within EAFIT campus.
* Upload of external maps not supported.
* Limited accuracy indoors without WiFi triangulation.

2. References
* IEEE (2024). “Augmented Reality in Campus Navigation.”
* Universidad EAFIT student survey (2023).
* Studies on AR-based navigation efficiency.

3. Specific Requirements (sample)
* R-02: The system shall allow searching for classrooms or points of interest within 2 seconds.
* R-03: The system shall generate navigation routes within 3 seconds.
* R-05: The system shall enable camera-based AR overlays within 5 seconds of activation.
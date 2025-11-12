📦 Deliverables

# Deliverable 1:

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

# Deliverable 2:

## Diagrams:

 - Deployment

![WhatsApp Image 2025-10-15 at 5 48 18 PM (2)](https://github.com/user-attachments/assets/bab745ca-78df-4f67-8dd7-58f7dee0b7eb)

 - Mockups
<img width="678" height="368" alt="image" src="https://github.com/user-attachments/assets/55051619-323a-468e-b079-1c133e0bd6fc" />
<br>
<br>
<img width="678" height="368" alt="image" src="https://github.com/user-attachments/assets/78d253e0-9e61-486b-90b7-7fb08a6d24d9" />
<br>
<br>
<img width="678" height="368" alt="image" src="https://github.com/user-attachments/assets/3541f7a6-abd8-4cdb-aaa4-0a3a0ae5a8dc" />
<br>
<br>
<br>

 - Components
<img width="678" height="421" alt="image" src="https://github.com/user-attachments/assets/994b3ac2-db52-46f3-a90a-c7d63e3a079f" />
<br>
<br>

- Database
<img width="678" height="574" alt="image" src="https://github.com/user-attachments/assets/d187a987-e090-4f7f-bebc-eedb59c9ea22" />

## Sprint retrospective

- Continue: We should continue working with the weekly meetings between teamates in the project, keeping up the others on the information about the work that has been done during the week and planning ahead what should and shouldn't be done.

- Stop: Stop the unnecesary branches inside the git. Making the code modularized in order to not rewrite the same file inside the same push of the branch.

# Deliverable 3:

1. Architecture & Data


1.1. Deployment Diagram

![WhatsApp Image 2025-10-15 at 5 48 18 PM (2)](https://github.com/user-attachments/assets/7afa6782-fd14-454a-ae61-4451d039eec6)


We decided to not use gemini, instead using a package of vit-base-beans which enables us to make it analyze and detect images. And with it the device changed to.

1.2. Component Diagram 

![WhatsApp Image 2025-10-15 at 7 29 39 PM](https://github.com/user-attachments/assets/7efd1762-2e81-414d-8b39-b05940da0803)



We changed it because it was also made with elements that now we will not use, so we eliminated it.

1.3. Data Model
![WhatsApp Image 2025-10-15 at 6 19 22 PM](https://github.com/user-attachments/assets/722c9985-8fcd-4108-aab2-372b6b6c3f13)



We had overcomplicated ourselves so we went to the really necessary and the rest we cut, because if we wanted something well done it needed to be compact, if one tries to do everything, one end up doing nothing

2. Corporate Image

<img width="270" height="270" alt="image" src="https://github.com/user-attachments/assets/b4bb8990-9e62-45b4-87cd-54ef80651523" />
<img width="452" height="268" alt="image" src="https://github.com/user-attachments/assets/c241087a-5b26-454e-baf2-9200ac643d62" />
<img width="434" height="323" alt="image" src="https://github.com/user-attachments/assets/a480cd54-ba8a-4664-a661-365ee516485b" />


SLOGAN: Profesionally reuniting you with your forgetfulness

3. Video retrospective

https://youtu.be/uG4NfKn_upw


4. Sprint Retrospective:

We need to continue progressing through the sprints in a circular fashion. By this, we mean that all three team members review everyone's progress to ensure it's correct and fully functional. We need to start improving the project wiki so we don't lose our grade for omitting items we submitted elsewhere. We also need to accelerate our sprint progress. We must stop focusing solely on code updates and start considering overall progress, including the backlog and the wiki.


# Deliverable 4:

<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here’s the section formatted cleanly in <strong>Markdown</strong>, ready to paste directly into your <strong>GitHub Wiki</strong>:</p>
<hr>
<h2>1. Project Requirements</h2>

Requirement ID | Requirement Description | Developed | Sprint
-- | -- | -- | --
R1 | The system must allow users to register and log in. | Yes | 1
R2 | The system must allow users to post a lost or found item with details and images. | Yes | 2
R3 | The system must store and display items in a database (SQLite3). | Yes | 2
R4 | The system must allow searching and filtering items. | Yes | 3
R5 | The system must use an AI model to analyze uploaded images (vit-base-beans). | Yes | 3
R6 | The system must show item locations on a map. | Yes | 4
R7 | The interface must be responsive and user-friendly. | Yes | 4


<hr>
<h2>2. System Design</h2>
<h3>2.1 Deployment View</h3>
<p>The system architecture follows a client–server model. The <strong>client</strong> (web browser or mobile device) communicates with the <strong>server</strong>, which hosts the Django application, AI model, and SQLite3 database. The backend processes requests, performs AI-based image analysis using the vit-base-beans model, and returns structured responses to the frontend.</p>
<p><strong>Technologies Used:</strong></p>
<ul>
<li>
<p><strong>Backend:</strong> Python 3.11, Django 5.x</p>
</li>
<li>
<p><strong>Frontend:</strong> HTML5, CSS3, Bootstrap 5</p>
</li>
<li>
<p><strong>AI Library:</strong> vit-base-beans</p>
</li>
<li>
<p><strong>Database:</strong> SQLite3</p>
</li>
<li>
<p><strong>Environment:</strong> Localhost / Linux</p>
</li>
</ul>
<hr>
<p>¿Quieres que te pase ahora también la parte <strong>2.2 Implementation View</strong> y <strong>2.3 Data Model</strong> para continuar el formato del Wiki?</p></body></html><!--EndFragment-->
</body>
</html>
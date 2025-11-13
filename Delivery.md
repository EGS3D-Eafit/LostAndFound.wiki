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
<img width="1062" height="551" alt="image" src="https://github.com/user-attachments/assets/ce5e19b5-4bb7-4234-ac8a-5c3c9012bf71" />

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

2.2. Implementation View 

<img width="1333" height="770" alt="image" src="https://github.com/user-attachments/assets/30676b51-eeca-4a8d-936e-937812bbff13" />


2.3. Data Model

<img width="975" height="341" alt="image" src="https://github.com/user-attachments/assets/aff7bc6d-9114-4042-ab31-c4230ffae017" />

<html>
<body>
<!--StartFragment--><h2 data-start="3248" data-end="3274">3. Usability Analysis</h2>

</body>
</html>

4. Video

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3a5edc3b-7fff-7b2e-a3f5-10a8ef4a888c"><h1 dir="ltr" style="line-height:1.2;margin-top:6pt;margin-bottom:3pt;"><span style="font-size:20pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:700;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">6. Project Management</span></h1><br /><h1 dir="ltr" style="line-height:1.2;margin-top:6pt;margin-bottom:3pt;"><span style="font-size:13pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:700;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">6.1. Backlog</span></h1><br /><div dir="ltr" style="margin-left:0pt;" align="left">
Requirement | Acceptance Criteria | Status | Responsible
-- | -- | -- | --
R1 | User can register and log in successfully. | Done | David Ballesteros
R2 | User can create a new “Lost” or “Found” entry. | Done | Simón Tovar
R3 | Items persist in the SQLite database. | Done | David Quintero
R4 | Search returns relevant results. | Done | Simón Tovar
R5 | Uploaded images are analyzed by vit-base-beans. | Done | David Ballesteros
R6 | Items appear on the map with correct coordinates. | Done | David Quintero
R7 | Layout adapts to mobile screens. | Done | Simón Tovar

</div><br /><br /><br /><h1 dir="ltr" style="line-height:1.2;margin-top:6pt;margin-bottom:3pt;"><span style="font-size:13pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:700;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">6.2. Weekly Meetings</span></h1><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Everything is on the weekly part.</span></p><br /><br /><h1 dir="ltr" style="line-height:1.2;margin-top:6pt;margin-bottom:3pt;"><span style="font-size:13pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:700;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">6.3. Retrospective</span></h1><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The team agreed that it is important to continue maintaining constant communication through GitHub commits and meetings, as well as to keep testing features incrementally to ensure stable progress. Moving forward, the group aims to automate deployment and testing processes to improve efficiency and reduce manual errors. Additionally, it was decided to avoid overcomplicating the project scope with unnecessary features and to stop performing last-minute code refactors close to delivery dates in order to maintain stability and organization throughout development.</span></p></b><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

<html>
<body>
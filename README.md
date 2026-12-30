<img src="assets/hero.svg" alt="Induwara Ihalavithana, full-stack and AI/ML engineer" width="100%">

<p align="center">
<a href="https://induwara-ihalavithana.vercel.app"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-7C3AED?style=for-the-badge"></a>
<a href="https://www.linkedin.com/in/induwara-ihalavithana-06a998342"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge"></a>
<a href="https://induwara-ihalavithana.vercel.app/cv/Induwara-Ihalavithana-CV.pdf"><img alt="CV" src="https://img.shields.io/badge/CV-BE185D?style=for-the-badge"></a>
<a href="mailto:induwara.ihalavithana@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-C2410C?style=for-the-badge"></a>
</p>

I'm a final-year **BSc (Hons) Computer Science and Technology** student at Uva Wellassa University of Sri Lanka (graduating 2027). I look for problems people face in Sri Lanka and build the whole solution: the database, the server, the AI model where it helps, the screens people use, and the tests that keep it working. My four platforms work in **English, සිංහල and தமிழ்**.

**Open to software engineering and AI/ML internships and graduate roles.**

| Project | In one line | Built with |
|---|---|---|
| [Sharing Excess](#sharing-excess) | Give spare food and essentials to people nearby | Django, HTMX, PostGIS, Celery |
| [ConferenceHub](#conferencehub) | Run a conference from sign-up to check-in | Next.js, GraphQL, FastAPI, MongoDB |
| [LandAlert](#landalert) | Warn others about a flood, a blocked road or a power cut | Java, Spring Boot, Angular, Oracle |
| [SmartAgri](#smartagri) | AI crop advice and a marketplace for farmers (team of 4) | React, FastAPI, XGBoost, PostgreSQL |
| [Network Automation Lab](#network-automation-lab) | Set up a server's network with one command | Ansible, Ubuntu Server, Netplan |
| [My Portfolio](#my-portfolio) | My website, with a free study guide | Next.js, TypeScript, Tailwind CSS |

---

## Sharing Excess

<a href="https://github.com/InduwaraIhalavithana/Sharing-Excess"><img src="assets/b-se.svg" alt="Sharing Excess" width="100%"></a>

**The problem:** good food and usable things are thrown away while families nearby go without.

**The solution:** a home, hotel, shop or temple posts what it can spare. People in the same district see it first, then the districts next door. Asking for something holds that amount at once, so it is never promised twice. Phone numbers and addresses are shared only after the donor says yes. Approved NGOs can also request food and run community events. No money changes hands.

- **Nothing is given away twice**, even if many people ask in the same second
- **Live updates** for stock, requests and notifications, without reloading the page
- **Made for everyone:** three languages, light and dark themes, phone layout, installable as an app, low-data mode
- **887 automatic tests:** 698 unit tests and 189 in a real browser, with accessibility checks in all three languages

<p>
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
<img alt="Django" src="https://img.shields.io/badge/Django-0C4B33?style=for-the-badge&logo=django&logoColor=white">
<img alt="HTMX" src="https://img.shields.io/badge/HTMX-3366CC?style=for-the-badge&logo=htmx&logoColor=white">
<img alt="Alpine.js" src="https://img.shields.io/badge/Alpine.js-5B8A9A?style=for-the-badge&logo=alpinedotjs&logoColor=white">
<img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-0891B2?style=for-the-badge&logo=tailwindcss&logoColor=white">
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">
<img alt="PostGIS" src="https://img.shields.io/badge/PostGIS-336791?style=for-the-badge">
<img alt="Redis" src="https://img.shields.io/badge/Redis-D82C20?style=for-the-badge&logo=redis&logoColor=white">
<img alt="Celery" src="https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white">
<img alt="WebSockets" src="https://img.shields.io/badge/WebSockets-6D28D9?style=for-the-badge">
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
<img alt="nginx" src="https://img.shields.io/badge/nginx-009639?style=for-the-badge&logo=nginx&logoColor=white">
<img alt="Playwright" src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge">
<img alt="SonarCloud" src="https://img.shields.io/badge/SonarCloud-F3702A?style=for-the-badge">
<img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white">
</p>

<table>
<tr>
<td width="50%" valign="top"><img src="assets/se-home.jpg" alt="what the platform does, with live numbers" width="100%"><br><sub><b>Home</b>: what the platform does, with live numbers</sub></td>
<td width="50%" valign="top"><img src="assets/se-find.jpg" alt="food and essentials with filters" width="100%"><br><sub><b>Find</b>: food and essentials with filters</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/se-map.jpg" alt="what is on offer across the island" width="100%"><br><sub><b>District map</b>: what is on offer across the island</sub></td>
<td width="50%" valign="top"><img src="assets/se-donor.jpg" alt="accept or decline requests" width="100%"><br><sub><b>Donor dashboard</b>: accept or decline requests</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/se-dark.jpg" alt="clothes, school and baby items, in dark mode" width="100%"><br><sub><b>Essentials</b>: clothes, school and baby items, in dark mode</sub></td>
<td width="50%" valign="top"><img src="assets/se-sinhala.jpg" alt="the same site in another language" width="100%"><br><sub><b>Sinhala</b>: the same site in another language</sub></td>
</tr>
</table>

#### What each technology does, in plain words

| Technology | What it does in this project |
|---|---|
| **Python + Django** | The main engine. It handles pages, accounts, rules and the admin area. |
| **HTMX** | Updates one part of a page without reloading all of it. |
| **Alpine.js** | Small interactions in the browser, such as opening a menu. |
| **Tailwind CSS** | Colours, spacing and layout, on phones and large screens. |
| **PostgreSQL** | The main storage for accounts, listings and requests. Its locks stop the same food being promised twice. |
| **PostGIS** | Teaches the database about maps, so it can work out which districts and listings are nearby. |
| **Redis** | Very fast short-term memory that carries live messages and the job queue. |
| **Celery** | A helper in the background that sends emails and runs timed jobs, so pages stay fast. |
| **Django Channels + WebSockets** | Keeps a line open to the browser, so new requests appear instantly. |
| **Web Push** | Notifications on your phone or computer, even when the site is closed. |
| **django-allauth + Argon2** | Safe sign-in with email and password, confirmed by an emailed code at sign-up. Passwords are stored scrambled. |
| **Docker Compose** | Packs the whole system so it starts the same way on any computer. |
| **nginx + gunicorn + uvicorn** | nginx is the front door that receives visitors; the other two run the app behind it. |
| **pytest** | Automatic tests that check every business rule. |
| **Playwright + axe** | A robot that clicks through the real site, and a checker that it works for people with disabilities. |
| **k6 + Lighthouse CI** | k6 tests many visitors at once; Lighthouse scores page quality and speed. |
| **CodeQL + ZAP + pip-audit** | Look for security holes in the code, the running site and the libraries. |
| **SonarCloud + Ruff + mypy** | Review code quality, style and data types to catch mistakes early. |
| **GitHub Actions** | Runs the checks automatically when code changes. |

**[View the code](https://github.com/InduwaraIhalavithana/Sharing-Excess)** · **[Demo video](https://lnkd.in/p/gKSmPbYW)** · **[All screenshots](https://github.com/InduwaraIhalavithana/Sharing-Excess#screenshots)**

---

## ConferenceHub

<a href="https://github.com/InduwaraIhalavithana/Conference-Manager"><img src="assets/b-ch.svg" alt="ConferenceHub" width="100%"></a>

**The problem:** running a conference means juggling sign-ups, full rooms, queues at the door and feedback.

**The solution:** organizers publish an event with its agenda, speakers and map. Attendees register without an account, confirm with an emailed code and get a QR ticket. When seats run out, a waitlist fills free ones automatically. At the door, any phone can scan tickets, even offline.

- **Seats are never overbooked**, even when many people register together
- **Offline check-in desk** that sends its scans when the internet returns
- **Live Q&A** during the event, then session ratings and analytics afterwards
- **Over 500 automatic tests:** 232 for the API, 55 for the website and 269 runs in a real browser

<p>
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
<img alt="Next.js" src="https://img.shields.io/badge/Next.js-475569?style=for-the-badge&logo=nextdotjs&logoColor=white">
<img alt="React" src="https://img.shields.io/badge/React-087EA4?style=for-the-badge&logo=react&logoColor=white">
<img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-0891B2?style=for-the-badge&logo=tailwindcss&logoColor=white">
<img alt="shadcn/ui" src="https://img.shields.io/badge/shadcn/ui-475569?style=for-the-badge&logo=shadcnui&logoColor=white">
<img alt="GraphQL" src="https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white">
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
<img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white">
<img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-2E7D32?style=for-the-badge&logo=mongodb&logoColor=white">
<img alt="Redis" src="https://img.shields.io/badge/Redis-D82C20?style=for-the-badge&logo=redis&logoColor=white">
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
<img alt="pytest" src="https://img.shields.io/badge/pytest-0A7EA4?style=for-the-badge&logo=pytest&logoColor=white">
<img alt="Vitest" src="https://img.shields.io/badge/Vitest-5B7F16?style=for-the-badge&logo=vitest&logoColor=white">
<img alt="Playwright" src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge">
<img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white">
</p>

<table>
<tr>
<td width="50%" valign="top"><img src="assets/ch-home.jpg" alt="the next conference with a live countdown" width="100%"><br><sub><b>Home</b>: the next conference with a live countdown</sub></td>
<td width="50%" valign="top"><img src="assets/ch-conference.jpg" alt="agenda and registration together" width="100%"><br><sub><b>Conference page</b>: agenda and registration together</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/ch-dashboard.jpg" alt="registrations and check-ins at a glance" width="100%"><br><sub><b>Organizer dashboard</b>: registrations and check-ins at a glance</sub></td>
<td width="50%" valign="top"><img src="assets/ch-analytics.jpg" alt="sign-ups by day and arrivals" width="100%"><br><sub><b>Analytics</b>: sign-ups by day and arrivals</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/ch-qa.jpg" alt="questions sorted by votes" width="100%"><br><sub><b>Live Q&amp;A</b>: questions sorted by votes</sub></td>
<td width="50%" valign="top"><img src="assets/ch-light.jpg" alt="the same home page in warm colours" width="100%"><br><sub><b>Light theme</b>: the same home page in warm colours</sub></td>
</tr>
</table>

#### What each technology does, in plain words

| Technology | What it does in this project |
|---|---|
| **Next.js** | Builds the website and prepares pages on the server, so they open quickly. |
| **React** | Builds screens from reusable pieces, like a ticket card or a button. |
| **TypeScript** | JavaScript with labels on the data, so mistakes show up before users see them. |
| **Tailwind CSS + shadcn/ui** | Consistent styling, with ready-made menus and dialogs that work with keyboards and screen readers. |
| **next-intl** | Shows every page in English, Sinhala or Tamil. |
| **GraphQL (Strawberry + urql)** | Each screen asks for exactly the data it needs in one request. Strawberry answers; urql asks. |
| **Python + FastAPI** | The kitchen of the system: takes requests, checks the rules and sends back answers. |
| **MongoDB + Beanie** | Stores each conference with its days, speakers and languages as one flexible record. Beanie connects it to Python. |
| **Redis** | Fast memory for live updates, the job queue and blocking repeated password guesses. |
| **ARQ** | A background worker that sends emails and reminders and releases unconfirmed seats. |
| **Service worker** | A small script kept by the browser that lets the check-in desk work offline. |
| **qrcode + jsQR** | One draws the QR ticket; the other reads it through a phone camera. |
| **Leaflet** | The interactive map of conferences and venues. |
| **Recharts** | Draws the analytics charts. |
| **PyJWT + Argon2** | Sign-in passes that cannot be forged, and passwords stored in scrambled form. |
| **pytest + Vitest + Playwright** | Test the API, the website pieces, and the whole site in a real browser. |
| **axe + Lighthouse CI** | Check accessibility, speed and page quality. |
| **Ruff + mypy + ESLint** | Read the code automatically and point out mistakes. |
| **Docker + uv** | Docker starts the databases with one command; uv installs the exact Python libraries. |
| **GitHub Actions** | Runs all the checks on every pull request. |

**[View the code](https://github.com/InduwaraIhalavithana/Conference-Manager)** · **[Demo video](https://lnkd.in/p/gj-ebwA3)** · **[Everything explained in plain words](https://github.com/InduwaraIhalavithana/Conference-Manager/blob/main/docs/FEATURES_AND_TECH.md)**

---

## LandAlert

<a href="https://github.com/InduwaraIhalavithana/LandAlert"><img src="assets/b-la.svg" alt="LandAlert" width="100%"></a>

**The problem:** when a road floods or a tree falls on a power line, the people who see it have no simple place to tell everyone else.

**The solution:** a person with an account chooses what they see and sets a pin on the street map. Others confirm it, say it is not true, or say it is over. Everyone can read the warnings without an account. They end by themselves after some hours. The warnings are not official, and every page says so.

- **Private:** nobody sees who posted, comments show "Member 1" and "Member 2", and the site never asks where you are
- **Reading goes on when the database is down:** the last known list stays, and the page says how old it is
- **"Notify me" emails** when a warning is confirmed, disputed, cleared or hidden
- **1,256 automatic tests:** 196 for the API on a real Oracle database, 828 for the website and 232 in a real browser

It runs on one computer and is not hosted online. All warnings in the pictures are made up. The street map is © OpenStreetMap contributors.

<p>
<img alt="Java" src="https://img.shields.io/badge/Java-B45309?style=for-the-badge">
<img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-4B8B2B?style=for-the-badge&logo=springboot&logoColor=white">
<img alt="Angular" src="https://img.shields.io/badge/Angular-C3002F?style=for-the-badge&logo=angular&logoColor=white">
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
<img alt="Oracle Database" src="https://img.shields.io/badge/Oracle%20Database-B3261E?style=for-the-badge">
<img alt="Flyway" src="https://img.shields.io/badge/Flyway-B91C1C?style=for-the-badge&logo=flyway&logoColor=white">
<img alt="Leaflet" src="https://img.shields.io/badge/Leaflet-3F6212?style=for-the-badge&logo=leaflet&logoColor=white">
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
<img alt="nginx" src="https://img.shields.io/badge/nginx-009639?style=for-the-badge&logo=nginx&logoColor=white">
<img alt="JUnit" src="https://img.shields.io/badge/JUnit-1F7A4D?style=for-the-badge&logo=junit5&logoColor=white">
<img alt="Vitest" src="https://img.shields.io/badge/Vitest-5B7F16?style=for-the-badge&logo=vitest&logoColor=white">
<img alt="Playwright" src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge">
<img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white">
</p>

<table>
<tr>
<td width="50%" valign="top"><img src="assets/la-warnings.jpg" alt="every active warning on a map and as a list, in dark mode" width="100%"><br><sub><b>Warnings</b>: every active warning on a map and as a list, in dark mode</sub></td>
<td width="50%" valign="top"><img src="assets/la-warning.jpg" alt="how sure it is, when it ends, what to do and who to call" width="100%"><br><sub><b>One warning</b>: how sure it is, when it ends, what to do and who to call</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/la-comments.jpg" alt="numbers instead of names" width="100%"><br><sub><b>Votes and comments</b>: numbers instead of names</sub></td>
<td width="50%" valign="top"><img src="assets/la-post.jpg" alt="choose the type and set the pin" width="100%"><br><sub><b>Post a warning</b>: choose the type and set the pin</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/la-sinhala.jpg" alt="the same page in another language" width="100%"><br><sub><b>Sinhala</b>: the same page in another language</sub></td>
<td width="50%" valign="top"><img src="assets/la-help.jpg" alt="emergency numbers and short answers" width="100%"><br><sub><b>Help</b>: emergency numbers and short answers</sub></td>
</tr>
</table>

#### What each technology does, in plain words

| Technology | What it does in this project |
|---|---|
| **Java + Spring Boot** | The engine: takes requests, checks the rules and sends emails in the background. |
| **Spring Security + Spring Session** | Sign-in with a cookie that scripts cannot read. Sessions are kept in the database. |
| **Angular + TypeScript** | Build the pages. A text missing in Sinhala or Tamil stops the build. |
| **Oracle Database** | Stores accounts, warnings, votes and comments. |
| **PL/SQL** | The rules for posting and voting live inside the database, where two people acting at the same moment meet. |
| **Flyway** | Changes the tables step by step, the same way on every computer. |
| **Leaflet + OpenStreetMap** | The street map with the pin. It loads only when you choose it. |
| **JTS** | Works out which of the 340 areas a pin is in. |
| **nginx** | The front door: sends the pages and strict security rules. |
| **Docker Compose** | Starts everything with a double-click. |
| **Mailpit** | A test inbox, so no email leaves the computer. |
| **JUnit + Testcontainers** | Test the API on a real Oracle that starts just for the tests. |
| **Playwright + axe** | A robot that clicks through the real site, and a checker for accessibility. |
| **GitHub Actions** | Runs all the checks when code changes. |

**[View the code](https://github.com/InduwaraIhalavithana/LandAlert)** · **[Demo video](https://lnkd.in/p/gw75mq8S)** · **[What was measured, and what was not checked](https://github.com/InduwaraIhalavithana/LandAlert#measured-and-not-checked)**

---

## SmartAgri

<a href="https://github.com/Ravindu08/SmartAgri"><img src="assets/b-sa.svg" alt="SmartAgri" width="100%"></a>

**The problem:** choosing the wrong crop for the soil and weather costs a farmer a whole season.

**The solution:** farmers enter their soil and climate details, and an AI model suggests the three best crops **and explains why**. They can then follow a growing schedule, check the weather, estimate yield and price, and sell in the marketplace. Built by a **team of four**.

- **About 90% top-1 accuracy**, across 41 Sri Lankan crops
- **Local to Sri Lanka:** 25 districts, 15 agro zones and 34 soil types
- **Three roles:** land owner, trader and admin, each with its own dashboard
- **Safe demo checkout:** marketplace payments are simulated
- **Live updates and alerts:** orders change on screen at once, and background jobs send weather alerts and task reminders
- **Account safety:** email verification, download your data, delete your account
- **981 passing tests:** 526 backend, 106 frontend and 349 browser tests

<p>
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
<img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white">
<img alt="XGBoost" src="https://img.shields.io/badge/XGBoost-1769AA?style=for-the-badge">
<img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-D9772B?style=for-the-badge&logo=scikitlearn&logoColor=white">
<img alt="NumPy" src="https://img.shields.io/badge/NumPy-475569?style=for-the-badge&logo=numpy&logoColor=white">
<img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-B59B00?style=for-the-badge&logo=javascript&logoColor=white">
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
<img alt="React" src="https://img.shields.io/badge/React-087EA4?style=for-the-badge&logo=react&logoColor=white">
<img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white">
<img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-0891B2?style=for-the-badge&logo=tailwindcss&logoColor=white">
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">
<img alt="SQLAlchemy" src="https://img.shields.io/badge/SQLAlchemy-B91C1C?style=for-the-badge&logo=sqlalchemy&logoColor=white">
<img alt="Redis" src="https://img.shields.io/badge/Redis-D82C20?style=for-the-badge&logo=redis&logoColor=white">
<img alt="Celery" src="https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white">
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
<img alt="nginx" src="https://img.shields.io/badge/nginx-009639?style=for-the-badge&logo=nginx&logoColor=white">
<img alt="Playwright" src="https://img.shields.io/badge/Playwright-2E8B57?style=for-the-badge&logo=playwright&logoColor=white">
<img alt="Azure" src="https://img.shields.io/badge/Azure-0078D4?style=for-the-badge">
<img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white">
</p>

<table>
<tr>
<td width="50%" valign="top"><img src="assets/sa-home.jpg" alt="the starting point for farmers and traders" width="100%"><br><sub><b>Home</b>: the starting point for farmers and traders</sub></td>
<td width="50%" valign="top"><img src="assets/sa-crop.jpg" alt="the best crops and the reasons" width="100%"><br><sub><b>Crop recommendation</b>: the best crops and the reasons</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/sa-weather.jpg" alt="current conditions and a 7-day forecast" width="100%"><br><sub><b>Weather</b>: current conditions and a 7-day forecast</sub></td>
<td width="50%" valign="top"><img src="assets/sa-dashboard.jpg" alt="farms, active crops and alerts" width="100%"><br><sub><b>Land owner dashboard</b>: farms, active crops and alerts</sub></td>
</tr>
</table>

#### What each technology does, in plain words

| Technology | What it does in this project |
|---|---|
| **XGBoost + Random Forest** | Two AI models that learn from examples. They vote together on the best crop. |
| **scikit-learn + NumPy** | The machine-learning toolbox, and the fast maths underneath it. |
| **Explainable AI** | Follows the model's own decision steps to show which soil and weather values mattered. |
| **joblib** | Saves the trained model to a file so it does not have to learn again. |
| **Python + FastAPI** | Two separate services: one for accounts, farms and orders, and one for AI predictions. |
| **React** | Builds the interactive screens from reusable pieces. |
| **TypeScript** | Checks the code that talks to the servers, so a changed field is caught early. |
| **Vite** | Starts the website quickly while coding and packs it small for users. |
| **Tailwind CSS** | Handles the styling and the layout on every screen size. |
| **SWR** | Fetches data and keeps it fresh, so screens feel quick. |
| **PostgreSQL** | Stores users, farms, crops, listings and orders. |
| **SQLAlchemy + Alembic** | SQLAlchemy lets Python talk to the database; Alembic updates its structure safely. |
| **Redis + Celery** | A queue and a worker that send e-mail and run scheduled jobs in the background. |
| **WebSockets** | Tell an open page that something changed, so the screen updates without a reload. |
| **JWT + httpOnly cookie** | A short signed pass proves who you are; the long-lived one stays where page scripts cannot read it. |
| **Open-Meteo** | An outside service that supplies the live weather and forecast. |
| **jsPDF** | Creates PDF files in the browser. |
| **Docker + nginx** | Docker packs the services; nginx directs each visitor to the right one. |
| **Azure** | The cloud computer the site was deployed to (that server has since been removed). |
| **pytest + Vitest + Playwright** | Test the server, the website's code, and real journeys in a browser. |
| **GitHub Actions** | Tests every change, then builds and publishes the Docker images. |

**[View the code](https://github.com/Ravindu08/SmartAgri)** · **[Demo video](https://lnkd.in/p/gjkBFh8F)** · **[Full gallery](https://github.com/Ravindu08/SmartAgri/blob/main/SCREENSHOTS.md)**

---

## Network Automation Lab

<a href="https://github.com/InduwaraIhalavithana/Network-Automation-Lab"><img src="assets/b-lab.svg" alt="Network Automation Lab" width="100%"></a>

**The question:** what changes when a server is set up by a script instead of by hand?

I gave a server a fixed network address by typing every step, then changed its network settings with one Ansible command from a second machine, without logging in to the server.

<p>
<img alt="Ansible" src="https://img.shields.io/badge/Ansible-C00000?style=for-the-badge&logo=ansible&logoColor=white">
<img alt="Ubuntu Server" src="https://img.shields.io/badge/Ubuntu%20Server-E95420?style=for-the-badge&logo=ubuntu&logoColor=white">
<img alt="Netplan" src="https://img.shields.io/badge/Netplan-7A3E9D?style=for-the-badge">
<img alt="VirtualBox" src="https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white">
</p>

<a href="https://lnkd.in/p/gkB9Xt8K"><img src="assets/lab.jpg" alt="Network automation demo video" width="70%"></a>

#### What each technology does, in plain words

| Technology | What it does in this project |
|---|---|
| **Ansible** | Reads a list of instructions (a playbook) and carries them out on other computers. |
| **Netplan** | Ubuntu's network settings, written in a simple text file. |
| **Ubuntu Server** | The Linux system running on both machines. |
| **VirtualBox** | Runs two virtual computers inside one laptop, so it is safe to experiment. |
| **YAML** | The easy-to-read text format used for the instructions and settings. |

**[View the code](https://github.com/InduwaraIhalavithana/Network-Automation-Lab)** · **[Demo video](https://lnkd.in/p/gkB9Xt8K)**

---

## My Portfolio

<a href="https://induwara-ihalavithana.vercel.app"><img src="assets/b-pf.svg" alt="My Portfolio" width="100%"></a>

My website, with light and dark themes: project case studies, labs, research, my CV, and a free study guide of 26 slide decks for students who want to become full-stack or AI/ML engineers.

<p>
<img alt="Next.js" src="https://img.shields.io/badge/Next.js-475569?style=for-the-badge&logo=nextdotjs&logoColor=white">
<img alt="React" src="https://img.shields.io/badge/React-087EA4?style=for-the-badge&logo=react&logoColor=white">
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
<img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-0891B2?style=for-the-badge&logo=tailwindcss&logoColor=white">
<img alt="shadcn/ui" src="https://img.shields.io/badge/shadcn/ui-475569?style=for-the-badge&logo=shadcnui&logoColor=white">
<img alt="Motion" src="https://img.shields.io/badge/Motion-A21CAF?style=for-the-badge">
<img alt="MDX" src="https://img.shields.io/badge/MDX-92400E?style=for-the-badge&logo=mdx&logoColor=white">
<img alt="Vitest" src="https://img.shields.io/badge/Vitest-5B7F16?style=for-the-badge&logo=vitest&logoColor=white">
<img alt="Vercel" src="https://img.shields.io/badge/Vercel-475569?style=for-the-badge&logo=vercel&logoColor=white">
</p>

<a href="https://induwara-ihalavithana.vercel.app"><img src="assets/portfolio-home.png" alt="Portfolio home page" width="70%"></a>

#### What each technology does, in plain words

| Technology | What it does in this project |
|---|---|
| **Next.js + React** | Build the pages ahead of time, so they open quickly. |
| **TypeScript** | Catches mistakes before the site is published. |
| **Tailwind CSS + shadcn/ui** | Styling, plus accessible ready-made buttons and menus. |
| **Motion** | The slide animations in the study guide. |
| **MDX** | Lets me write pages as simple text mixed with interactive pieces. |
| **Vitest** | Tests the website's pieces automatically. |
| **Vercel** | Hosts the site and republishes it whenever I update the code. |
| **Security headers** | The site tells browsers not to guess file types, not to be framed by other sites, and to limit what it shares. |

**[Visit the site](https://induwara-ihalavithana.vercel.app)** · **[View the code](https://github.com/InduwaraIhalavithana/My-Portfolio)**

---

## Research

**Blockchain and AI-Driven Pharmaceutical Supply Chain Framework for Secure Drug Traceability and Transaction Anomaly Detection** (final-year group research, ongoing)

The aim is to make every step of a medicine's journey traceable and to flag unusual transactions in the supply chain. I lead the AI part.

| Technology | What it does in this research |
|---|---|
| **Hyperledger Fabric** | A shared record book (blockchain) that approved organizations write to and nobody can quietly change. |
| **GS1** | A worldwide numbering standard that identifies each medicine pack. |
| **Isolation Forest** | An AI model that spots unusual records by how easily they stand apart from the rest. |
| **Autoencoder** | An AI model that learns what normal looks like, then flags what does not fit. |
| **Hyperledger Caliper** | Measures how fast the blockchain is and how much it can handle. |

## My toolbox

**Languages**
<p>
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
<img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-B59B00?style=for-the-badge&logo=javascript&logoColor=white">
<img alt="Java" src="https://img.shields.io/badge/Java-B45309?style=for-the-badge">
<img alt="SQL" src="https://img.shields.io/badge/SQL-336791?style=for-the-badge">
<img alt="Bash" src="https://img.shields.io/badge/Bash-3E8E2A?style=for-the-badge&logo=gnubash&logoColor=white">
</p>

**Websites and screens**
<p>
<img alt="React" src="https://img.shields.io/badge/React-087EA4?style=for-the-badge&logo=react&logoColor=white">
<img alt="Next.js" src="https://img.shields.io/badge/Next.js-475569?style=for-the-badge&logo=nextdotjs&logoColor=white">
<img alt="Angular" src="https://img.shields.io/badge/Angular-C3002F?style=for-the-badge&logo=angular&logoColor=white">
<img alt="HTMX" src="https://img.shields.io/badge/HTMX-3366CC?style=for-the-badge&logo=htmx&logoColor=white">
<img alt="Alpine.js" src="https://img.shields.io/badge/Alpine.js-5B8A9A?style=for-the-badge&logo=alpinedotjs&logoColor=white">
<img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-0891B2?style=for-the-badge&logo=tailwindcss&logoColor=white">
<img alt="shadcn/ui" src="https://img.shields.io/badge/shadcn/ui-475569?style=for-the-badge&logo=shadcnui&logoColor=white">
<img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white">
</p>

**Servers and data**
<p>
<img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white">
<img alt="Django" src="https://img.shields.io/badge/Django-0C4B33?style=for-the-badge&logo=django&logoColor=white">
<img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-4B8B2B?style=for-the-badge&logo=springboot&logoColor=white">
<img alt="GraphQL" src="https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white">
<img alt="SQLAlchemy" src="https://img.shields.io/badge/SQLAlchemy-B91C1C?style=for-the-badge&logo=sqlalchemy&logoColor=white">
<img alt="Celery" src="https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white">
<img alt="WebSockets" src="https://img.shields.io/badge/WebSockets-6D28D9?style=for-the-badge">
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">
<img alt="PostGIS" src="https://img.shields.io/badge/PostGIS-336791?style=for-the-badge">
<img alt="Oracle Database" src="https://img.shields.io/badge/Oracle%20Database-B3261E?style=for-the-badge">
<img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-2E7D32?style=for-the-badge&logo=mongodb&logoColor=white">
<img alt="Redis" src="https://img.shields.io/badge/Redis-D82C20?style=for-the-badge&logo=redis&logoColor=white">
</p>

**AI and machine learning**
<p>
<img alt="XGBoost" src="https://img.shields.io/badge/XGBoost-1769AA?style=for-the-badge">
<img alt="Random Forest" src="https://img.shields.io/badge/Random%20Forest-3F6212?style=for-the-badge">
<img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-D9772B?style=for-the-badge&logo=scikitlearn&logoColor=white">
<img alt="pandas" src="https://img.shields.io/badge/pandas-475569?style=for-the-badge&logo=pandas&logoColor=white">
<img alt="NumPy" src="https://img.shields.io/badge/NumPy-475569?style=for-the-badge&logo=numpy&logoColor=white">
</p>

**Running and delivering**
<p>
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
<img alt="nginx" src="https://img.shields.io/badge/nginx-009639?style=for-the-badge&logo=nginx&logoColor=white">
<img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white">
<img alt="Azure" src="https://img.shields.io/badge/Azure-0078D4?style=for-the-badge">
<img alt="Vercel" src="https://img.shields.io/badge/Vercel-475569?style=for-the-badge&logo=vercel&logoColor=white">
<img alt="Ansible" src="https://img.shields.io/badge/Ansible-C00000?style=for-the-badge&logo=ansible&logoColor=white">
</p>

**Testing and quality**
<p>
<img alt="pytest" src="https://img.shields.io/badge/pytest-0A7EA4?style=for-the-badge&logo=pytest&logoColor=white">
<img alt="JUnit" src="https://img.shields.io/badge/JUnit-1F7A4D?style=for-the-badge&logo=junit5&logoColor=white">
<img alt="Vitest" src="https://img.shields.io/badge/Vitest-5B7F16?style=for-the-badge&logo=vitest&logoColor=white">
<img alt="Playwright" src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge">
<img alt="axe" src="https://img.shields.io/badge/axe-663399?style=for-the-badge">
<img alt="k6" src="https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white">
<img alt="Lighthouse CI" src="https://img.shields.io/badge/Lighthouse%20CI-C2410C?style=for-the-badge&logo=lighthouse&logoColor=white">
<img alt="SonarCloud" src="https://img.shields.io/badge/SonarCloud-F3702A?style=for-the-badge">
<img alt="Ruff" src="https://img.shields.io/badge/Ruff-6D28D9?style=for-the-badge&logo=ruff&logoColor=white">
<img alt="mypy" src="https://img.shields.io/badge/mypy-1F5082?style=for-the-badge">
<img alt="ESLint" src="https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white">
</p>

## Away from the keyboard

University tennis team

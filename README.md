<h1 align="center">Kshitij Biroba Kolekar</h1>

<p align="center">
  <strong>Java Full-Stack Developer · Backend Engineering · Competitive Programming</strong>
</p>

<p align="center">
  PICT, Pune · B.Tech Computer Engineering · Class of 2028
</p>

<p align="center">
  <a href="https://kshitijkolekar.up.railway.app/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  <a href="https://linkedin.com/in/kshitij-kolekar-bb291433a"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge"></a>
  <a href="https://leetcode.com/Kshitijkolekar555"><img alt="LeetCode" src="https://img.shields.io/badge/LeetCode-161B22?style=for-the-badge&logo=leetcode&logoColor=FFA116"></a>
  <a href="https://codeforces.com/profile/kshitijkolekar555"><img alt="Codeforces" src="https://img.shields.io/badge/Codeforces-204B70?style=for-the-badge&logo=codeforces&logoColor=white"></a>
  <a href="https://www.codechef.com/users/cute_lice_51"><img alt="CodeChef" src="https://img.shields.io/badge/CodeChef-5B4638?style=for-the-badge&logo=codechef&logoColor=white"></a>
</p>

<table>
  <tr>
    <td align="center" width="25%"><h2>9.74</h2>CGPA / 10</td>
    <td align="center" width="25%"><h2>#2</h2>First-year batch rank</td>
    <td align="center" width="25%"><h2>1,500+</h2>DSA problems solved</td>
    <td align="center" width="25%"><h2>1,897</h2>LeetCode rating milestone</td>
  </tr>
</table>

## About

I'm a Computer Engineering student at Pune Institute of Computer Technology (PICT) and a Java full-stack developer interested in backend engineering, application security, relational databases and competitive programming.

I enjoy designing APIs, modelling data and transforming real workflows into software. My engineering experience includes campus access management, hotel reservations, event administration and a full-stack personal portfolio.

- **Experience:** Backend Developer — PICT In-house Internship, CampusAccess (July 2026–Present).
- **Currently learning:** Advanced DSA, low-level design, high-level design and distributed systems fundamentals.
- **Open to:** Software engineering, backend and full-stack internship opportunities.

## Achievements

| Recognition | Details |
| :--- | :--- |
| **First Runner-Up** | Cosmix 2026 · IIIT Sri City · Among 200+ teams |
| **Rank 2** | First-year B.Tech batch at PICT |
| **LeetCode Knight** | Contest rating milestone: 1,897 |
| **1,500+ DSA problems** | Across LeetCode, Codeforces and CodeChef |

## Experience

**Backend Developer — CampusAccess**  
PICT In-house Internship · July 2026–Present

- Develop secure REST APIs using Java 21, Spring Boot 3, Spring Security and Spring Data JPA.
- Work on authentication, visitor management and student gate-pass workflows.
- Implement backend business logic and relational data persistence using MySQL.

## Flagship projects

### 01 · CampusAccess

**A campus access and visitor management application built around secure backend workflows.**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![REST API](https://img.shields.io/badge/REST%20API-2563EB?style=flat-square)

[![CampusAccess public landing page](assets/campusaccess.webp)](https://visitors.pict.edu/)

*CampusAccess — public application interface.*

Campus access management involves more than collecting visitor information. Users have different permissions, records must be handled consistently, and the application needs a clear boundary between authentication and authorization.

**My contribution — backend development**

| Engineering area | Implementation focus |
| :--- | :--- |
| Security | JWT access and refresh tokens, BCrypt password hashing and role-based access control |
| API layer | REST endpoints, request validation and service-layer business logic |
| Persistence | Spring Data JPA and relational data modelling with MySQL |
| Application workflows | Visitor management, student gate passes, vehicle tracking and role-specific operations |
| Reliability and notifications | Audit logging, asynchronous email notifications and scheduled retries |

<details>
<summary><strong>Architecture & engineering notes</strong></summary>

```mermaid
flowchart LR
    A[Application UI] --> B[REST API]
    B --> C[Spring Security]
    C --> D[Service Layer]
    D --> E[Spring Data JPA]
    E --> F[(MySQL)]
    D --> G[Async email notifications]
```

The diagram is a high-level representation of the backend layers, not a diagram of the institution's internal deployment. The main engineering focus is keeping business rules separate from request handling and enforcing server-side authorization.

</details>

**[Visit the application](https://visitors.pict.edu/)** · **[Repository](https://github.com/Kshitijkolekar555/CampusAccess)**

---

### 02 · HotelMate

**Hotel management and reservation platform with a Java backend.**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-20252D?style=flat-square&logo=jsonwebtokens&logoColor=white)

[![HotelMate booking interface](assets/hotelmate.webp)](https://hotel-management-h.vercel.app/)

*HotelMate — team-developed application interface.*

A hotel reservation system needs to coordinate user accounts, available rooms, booking dates and management operations. The interesting problem is keeping application rules consistent rather than treating each action as a disconnected form.

**My contribution — backend development**

| Engineering area | Implementation focus |
| :--- | :--- |
| Account management | Authentication, JWT and email OTP workflow |
| Authorization | Role-based access to protected operations |
| Reservations and room management | REST APIs for bookings and room management |
| Data management | Relational persistence, service logic and centralized exception handling |
| Additional workflows | Billing, customer management, administrative operations and email notifications |

<details>
<summary><strong>Architecture & engineering notes</strong></summary>

```mermaid
flowchart LR
    A[Client] --> B[REST Controllers]
    B --> C[Security and Validation]
    C --> D[Booking Services]
    D --> E[Repository Layer]
    E --> F[(MySQL)]
```

The layered approach separates API handling, business logic and persistence. A reservation system is also a useful domain for studying transaction isolation and concurrency control.

</details>

**[Live demo](https://hotel-management-h.vercel.app/)** · **[Team repository](https://github.com/RiteshD11/Hotel-Management-Project)**

---

### 03 · AetherSAR

**A team hackathon prototype for visualizing results from synthetic aperture radar image analysis.**

![Frontend](https://img.shields.io/badge/Frontend%20Engineering-2563EB?style=flat-square)
![Computer Vision](https://img.shields.io/badge/Computer%20Vision-455A64?style=flat-square)
![Hackathon](https://img.shields.io/badge/36h%20Hackathon-7C3AED?style=flat-square)

[![AetherSAR team demo interface](assets/aethersar.webp)](https://aether-sar-code-atlantis-mgzt.vercel.app/)

*Team CodeAtlantis project interface — Cosmix 2026, IIIT Sri City.*

My role was frontend development. The goal was to present the team's image analysis output in an accessible interface, bringing together the model integration developed by the team and a clear user-facing experience.

| Contribution | Focus |
| :--- | :--- |
| Frontend | Application interface and responsive presentation |
| Visualization | Presenting sample analysis outputs clearly |
| Team integration | Connecting the interface to the overall hackathon prototype |

The team secured **First Runner-Up at Cosmix 2026 (IIIT Sri City), among 200+ teams**. This was a collaborative hackathon prototype.

**[Live demo](https://aether-sar-code-atlantis-mgzt.vercel.app/)** · **[Team repository](https://github.com/RohitRPokalwar/aetherSAR_CodeAtlantis)**

---

### 04 · Engineering Portfolio

**A personal portfolio that is also a full-stack content management application.**

![Java 21](https://img.shields.io/badge/Java%2021-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot 4](https://img.shields.io/badge/Spring%20Boot%204-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&logo=thymeleaf&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-13131D?style=flat-square&logo=railway&logoColor=white)

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Public website</strong><br>
      Project case studies, experience, achievements, competitive programming, education, certificates, résumé download, responsive layout and theme switching.
    </td>
    <td width="50%" valign="top">
      <strong>Content management</strong><br>
      Authenticated editing, validation, revision history, private notes, image uploads, résumé replacement, and backup/restore.
    </td>
  </tr>
</table>

The portfolio is designed to let its owner update content without manually editing code or redeploying after every change. Behind the interface is a Spring Boot application with persistence, migration management and protected administration.

**Technical highlights:** Java 21 · Spring Boot 4 · Spring Security · Spring Data JPA · Thymeleaf · Flyway · Railway deployment.

**[Explore the live portfolio](https://kshitijkolekar.up.railway.app/)**

*Source code is maintained privately; the public website is available separately.*

## Leadership & positions of responsibility

| Role | Event | Contribution |
| :--- | :--- | :--- |
| **Tech Lead** | PULZION'26 · PICT ACM Student Chapter | Designed and developed an admin portal to centralize event operations. |
| **Event Lead** | HackNova'26 | Led a multi-round hackathon comprising an online assessment, a 24-hour virtual hackathon and an offline final evaluation. |
| **Event Lead** | CodeLicious'26 | Coordinated problem-setting, contest execution and operations for an ICPC-style competitive programming contest. |

*October 2026 · PICT, Pune*

## Certifications

| NPTEL course | Recognition | Score |
| :--- | :--- | :---: |
| **Fundamental Algorithms: Design & Analysis** — IIT Kharagpur | Elite + Gold · Top 1% | **93%** |
| **Augmenting Design Thinking with HCI** | Elite + Topper · Top 1% | **94%** |
| **Retail Marketing Strategy** | Top 1% | **96%** |

## Competitive programming

<table>
  <tr>
    <td align="center" width="33%"><strong>1,000+</strong><br>LeetCode problems</td>
    <td align="center" width="33%"><strong>50+</strong><br>LeetCode SQL problems</td>
    <td align="center" width="33%"><strong>Knight</strong><br>LeetCode contest badge</td>
  </tr>
</table>

[![LeetCode contest rating milestone](assets/leetcode-rating.webp)](https://leetcode.com/Kshitijkolekar555)

*Recorded LeetCode rating milestone. Current contest statistics may change.*

I approach problems by identifying constraints, deriving an efficient strategy, checking edge cases and explaining the time and space complexity.

| Platform | Recorded rating | Profile |
| :--- | :---: | :--- |
| LeetCode | 1,897 · Knight | [LeetCode](https://leetcode.com/Kshitijkolekar555) |
| Codeforces | 1,238 | [Codeforces](https://codeforces.com/profile/kshitijkolekar555) |
| CodeChef | 1,494 | [CodeChef](https://www.codechef.com/users/cute_lice_51) |

*Ratings are milestones from my résumé, not live counts.*

## Technology stack

| Domain | Technologies |
| :--- | :--- |
| **Languages** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white) |
| **Backend** | ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white) ![Hibernate](https://img.shields.io/badge/JPA%20%2F%20Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-20252D?style=flat-square&logo=jsonwebtokens&logoColor=white) ![JDBC](https://img.shields.io/badge/JDBC-ED8B00?style=flat-square) ![REST APIs](https://img.shields.io/badge/REST%20APIs-2563EB?style=flat-square) |
| **Databases** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-2563EB?style=flat-square) ![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat-square) ![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&logo=thymeleaf&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) |
| **Engineering tools** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white) ![Railway](https://img.shields.io/badge/Railway-13131D?style=flat-square&logo=railway&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white) ![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ%20IDEA-000000?style=flat-square&logo=intellijidea&logoColor=white) ![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square) |

**Computer science foundations:** Data Structures & Algorithms · OOP · DBMS · Operating Systems · Computer Networks · Data Warehousing & Data Mining

## Education

| Institution | Qualification | Result |
| :--- | :--- | :--- |
| Pune Institute of Computer Technology | B.Tech Computer Engineering · 2024–Present | CGPA **9.74/10** |
| Bharti Vidyapeeth College, Sangli | HSC · 2023–2024 | **94.33%**, PCM average **99%** |
| Ideal English School, Tasgaon | CBSE Class X · 2021–2022 | **96%** |

## Currently learning

Advanced dynamic programming and graph algorithms, system design, low-level design, database concurrency, distributed systems and software engineering fundamentals.

## GitHub activity

Explore my [public repositories](https://github.com/Kshitijkolekar555?tab=repositories) and contribution history below. Some team projects and personal applications are maintained in private repositories.

<!-- Retain the already-working Pac-Man animation markup from the existing GitHub README here. Its exact asset URL was not available for this revision. -->

---

<p align="center">
  <strong>Let's connect.</strong>
</p>
<p align="center">
  <a href="https://kshitijkolekar.up.railway.app/">Portfolio</a> ·
  <a href="https://linkedin.com/in/kshitij-kolekar-bb291433a">LinkedIn</a> ·
  <a href="https://leetcode.com/Kshitijkolekar555">LeetCode</a>
</p>

# Mohammed Fahchouch

I build backend services, developer tools, and web and mobile apps. I'm a fifth-year software engineering student at **EHEIM Oujda**, looking for a **4–6 month PFE internship starting February 2027**.

[Visit my portfolio](https://fahchouch-mohammed.work) · [LinkedIn](https://www.linkedin.com/in/fahchchouch-mohammed) · [Email](mailto:fahchouchmd@gmail.com)

<a href="https://fahchouch-mohammed.work"><img width="100%" src="assets/portfolio-home.png" alt="Homepage of Mohammed Fahchouch's portfolio, with links to projects, experience, and his résumé"></a>

## Smart City · Four services behind one gateway

[**AuthGateway**](https://github.com/fahchouchsm/auth-gateway-springboot) is the Spring Boot entry point for my Smart City project. It validates the JWT, selects a service by URL prefix, and forwards the user's ID and role. Docker Compose connects the platform's 11 containers.

<a href="https://github.com/fahchouchsm/auth-gateway-springboot/blob/main/src/main/resources/microservices.json"><img width="100%" src="assets/smart-city.svg" alt="AuthGateway routes /api/city/ to FixMyCity, /api/event/ to EventsHandler, /api/busway/ to BusWay, and /api/jobs/ to JobFinder."></a>

| Service | What it handles | Technology |
| --- | --- | --- |
| [FixMyCity](https://github.com/fahchouchsm/fixmycity) | User registration and the data model for civic reports | ASP.NET Core, EF Core, SQL Server |
| EventsHandler | City events and administration | ASP.NET Core, PostgreSQL |
| BusWay | Bus lines, stops, and geographic queries | Spring Boot, PostGIS |
| JobFinder | Local vacancies and applications | Symfony, Doctrine |

[Route configuration](https://github.com/fahchouchsm/auth-gateway-springboot/blob/main/src/main/resources/microservices.json) · [Request forwarding](https://github.com/fahchouchsm/auth-gateway-springboot/blob/main/src/main/java/ehei/pfa/authGetway/config/GatewayConfig.java)

## Developer tools

### BetterGit

BetterGit pairs a Java engine with a desktop client. I built both during my internship at CHU Mohammed VI in Oujda.

<img width="100%" src="assets/bettergit-workbench.svg" alt="BetterGit Core stages and commits changes alongside the Desktop client's interactive commit graph">

- [**Core**](https://github.com/fahchouchsm/betterGit-core) · Java 21, JGit, Picocli. Inspect repositories, stage selected changes, and draft commit messages from staged diffs.
- [**Desktop**](https://github.com/fahchouchsm/betterGit-desktop) · Tauri, React, TypeScript. Browse branches and commits visually and stage changes by drag and drop.

### [Java2Diagram](https://github.com/fahchouchsm/Java2Diagram)

A CLI that reads Java source with JavaParser and turns classes and their relationships into PlantUML diagrams. Export to SVG, PNG, or PlantUML.

```bash
java2diagram src/main/java -f svg -o diagram.svg
```

<details>
<summary>View a generated UML diagram for a Blackjack project</summary>
<br>
<img width="620" src="assets/java2diagram-blackjack.png" alt="Generated UML diagram of the Blackjack project's game controller, player, dealer, and card model">
</details>

## Web & mobile

### [CasaChores](https://github.com/fahchouchsm/CasaChores)

A home-services marketplace built with React, TypeScript, Node.js, and Socket.IO. Customers can search by service and city, compare providers, and message them directly.

<a href="https://github.com/fahchouchsm/CasaChores"><img width="100%" src="assets/casachores-demo.png" alt="CasaChores search concept showing three example home-cleaning services in Casablanca, with neighborhood, rating, price, and contact options."></a>

<sub>Search concept for Casablanca with sample listings and stock photography.</sub>
<!-- Pexels photos, in display order: https://www.pexels.com/photo/3768914/ | https://www.pexels.com/photo/6195132/ | https://www.pexels.com/photo/5591831/ -->

### [JobMa](https://github.com/fahchouchsm/jobma)

A React Native and Expo app for job seekers in Morocco. Filter opportunities by city and work mode, save offers, and track applications through interviews.

<a href="https://github.com/fahchouchsm/jobma"><img width="100%" src="assets/jobma.png" alt="JobMa demo screens for discovering openings, reading a job description, and tracking applications."></a>

## More projects

- [**Le Défi Français**](https://github.com/fahchouchsm/Le-Defi-Francais) · An offline desktop app for TCF B2 practice with 24 levels and 300 original questions.
- [**Cold Chain**](https://github.com/fahchouchsm/espWeather) · An ESP8266 sends temperature and humidity readings from a DHT11 sensor to a Django REST API.
- [**Skillz Hire**](https://github.com/fahchouchsm/Skillz_Hire) · A freelance marketplace with seller profiles, service categories, and real-time messaging.

## Core stack

- **Backend:** Java 21, Spring Boot, C# / .NET, Node.js, Python
- **Frontend & desktop:** TypeScript, React, Next.js, Tauri
- **Data & tooling:** PostgreSQL, MySQL, Docker, CI/CD, Playwright, SonarQube

<a href="https://fahchouch-mohammed.work">
  <picture>
    <source media="(max-width: 960px)" srcset="assets/profile-mobile.png">
    <img width="100%" src="assets/profile.png" alt="Mohammed Fahchouch. Developer tools and distributed systems. The ring represents 25 commits to Smart City in silver and six to Remise in blue.">
  </picture>
</a>

**[Portfolio](https://fahchouch-mohammed.work)**  ·  [CV (PDF)](https://fahchouch-mohammed.work/cv/CV_Fahchouch_Mohammed.pdf)  ·  [LinkedIn](https://www.linkedin.com/in/fahchchouch-mohammed/)  ·  [Email](mailto:fahchouchmd@gmail.com)

I work mainly in Java and TypeScript. I'm in my final year at EHEIM Oujda and looking for a **4–6 month PFE internship starting in February 2027**.

## [BetterGit](https://github.com/fahchouchsm/betterGit-desktop)

During my internship at CHU Mohammed VI in Oujda, I built a [Java Git engine](https://github.com/fahchouchsm/betterGit-core) and a [Tauri desktop client](https://github.com/fahchouchsm/betterGit-desktop). Drag files into staging, draft a commit message from the diff, or select a commit to see what changed.

<a href="https://github.com/fahchouchsm/betterGit-desktop/commit/f1cb26741cb3c1a0149ac2838e91a4e7558dfcda">
  <picture>
    <source media="(max-width: 960px)" srcset="assets/bettergit-compact.svg">
    <img width="100%" src="assets/bettergit-workbench.svg" alt="BetterGit Desktop commit history with matching code changes from f1cb267, 7dd9bf3, and 739b77e.">
  </picture>
</a>

## Team contributions

### [Smart City](https://github.com/Mouhammed2/smart-city)

I built [AuthGateway](https://github.com/fahchouchsm/auth-gateway-springboot) in Spring Boot to authenticate requests for four city services. The gateway checks the JWT and forwards the user's ID and role to the service that matches the request path.

I updated the React app to [restore the previous page after sign-in](https://github.com/Mouhammed2/smart-city/pull/1) when a session expires. I also helped configure [Docker and Nginx](https://github.com/Mouhammed2/smart-city/pull/2) for deployment.

<a href="https://github.com/fahchouchsm/auth-gateway-springboot/blob/main/src/main/resources/microservices.json">
  <picture>
    <source media="(max-width: 960px)" srcset="assets/smart-city-compact.svg">
    <img width="100%" src="assets/smart-city.svg" alt="AuthGateway routes /api/city/ to FixMyCity, /api/event/ to EventsHandler, /api/busway/ to BusWay, and /api/jobs/ to JobFinder.">
  </picture>
</a>

<details>
<summary>Explore the four services and the gateway code</summary>

Docker Compose connects the platform's 11 containers. The [route configuration](https://github.com/fahchouchsm/auth-gateway-springboot/blob/main/src/main/resources/microservices.json) maps each path to a service. [GatewayConfig.java](https://github.com/fahchouchsm/auth-gateway-springboot/blob/main/src/main/java/ehei/pfa/authGetway/config/GatewayConfig.java) handles forwarding.

- [FixMyCity](https://github.com/fahchouchsm/fixmycity) handles registration and models civic reports in ASP.NET Core and SQL Server.
- **EventsHandler** manages city events with ASP.NET Core and PostgreSQL.
- **BusWay** uses Spring Boot and PostGIS for routes, stops, and geographic queries.
- **JobFinder** covers vacancies and applications with Symfony and Doctrine.

</details>

### [Remise](https://github.com/ahmedbouabdallaoui/Remise)

I added [Spring JDBC queries for discount rules](https://github.com/ahmedbouabdallaoui/Remise/commit/02fcd00e778b5f6d3d076f96fd45609c357125cc) and [endpoints to create and retrieve transactions](https://github.com/ahmedbouabdallaoui/Remise/commit/fca556411475232cba3114e4e37670217c5936b5). Each transaction records the amount before and after the discount.

## [JobMa](https://github.com/fahchouchsm/jobma)

A React Native and Expo app for job seekers in Morocco. Filter openings by city and work mode, save offers, and track applications through interviews.

<a href="https://github.com/fahchouchsm/jobma">
  <picture>
    <source media="(max-width: 960px)" srcset="assets/jobma-mobile.png">
    <img width="100%" src="assets/jobma.png" alt="Dark JobMa design preview with a sample hybrid developer opening in Casablanca and its progress from application to interview.">
  </picture>
</a>

<sub>Dark mode concept with sample data. [View both screens](assets/jobma.png)</sub>

## [CasaChores](https://github.com/fahchouchsm/CasaChores)

Compare local service providers by neighborhood, price, and rating, then message them directly. I built the search interface in React and TypeScript and the chat service with Node.js and Socket.IO.

<a href="https://github.com/fahchouchsm/CasaChores">
  <picture>
    <source media="(max-width: 960px)" srcset="assets/casachores-mobile.png">
    <img width="100%" src="assets/casachores-demo.png" alt="Three sample home-cleaning listings in Casablanca with prices, ratings, neighborhoods, and contact options.">
  </picture>
</a>

<sub>Search concept with sample listings and stock photography.</sub>
<!-- Pexels photos in display order https://www.pexels.com/photo/3768914/ | https://www.pexels.com/photo/6195132/ | https://www.pexels.com/photo/5591831/ -->

## [Portfolio case studies](https://fahchouch-mohammed.work/#projets)

- **MySQL Compass** · During my internship at SRMO, I built a desktop database explorer that generates test data. It sorts tables by their foreign keys so parent rows exist before other rows reference them.
- **Machine learning pipeline** · I prepared datasets in pandas, trained regression and nearest-neighbor models, and served predictions through a FastAPI endpoint running in Docker.

## More projects

- **Web** &nbsp; [Skillz Hire](https://github.com/fahchouchsm/Skillz_Hire) · [Monark](https://github.com/fahchouchsm/Monark-Ecom-Web-App) · [Club Sportif](https://github.com/fahchouchsm/clubSportifWeb) · [Oh Barber Dijon](https://github.com/fahchouchsm/Oh-Barber-DIJON) · [Portfolio](https://github.com/fahchouchsm/Portfolio)
- **Java** &nbsp; [Java2Diagram](https://github.com/fahchouchsm/Java2Diagram) · [JavaFX TCP Chat](https://github.com/fahchouchsm/ChatAppJavaTCP-JavaFX)
- **Language learning** &nbsp; [Le Défi Français](https://github.com/fahchouchsm/Le-Defi-Francais) · [TCF Coach](https://github.com/fahchouchsm/tcf-c1-trainer)
- **Devices** &nbsp; [Cold Chain IoT](https://github.com/fahchouchsm/espWeather) · [Ulauncher Bluetooth](https://github.com/fahchouchsm/ulauncher-bluetooth-manager-extention)

<details>
<summary>See Java2Diagram turn Java code into UML</summary>

```bash
java2diagram src/main/java -f svg -o diagram.svg
```

<img width="620" src="assets/java2diagram-blackjack.png" alt="UML generated from a Blackjack project showing the controller, players, dealer and cards.">
</details>

<details>
<summary>Preview my portfolio homepage</summary>
<br>
<a href="https://fahchouch-mohammed.work"><img width="100%" src="assets/portfolio-home.png" alt="My portfolio homepage with projects, experience, and résumé."></a>
</details>

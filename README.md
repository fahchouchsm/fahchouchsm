<a href="https://fahchouch-mohammed.work">
  <picture>
    <source media="(max-width: 960px)" srcset="assets/oujda-mobile.png">
    <img width="100%" src="assets/oujda.png" alt="Mohammed Fahchouch, software engineering student in Oujda, Morocco. Visit my portfolio.">
  </picture>
</a>

**[Portfolio](https://fahchouch-mohammed.work)**  ·  [CV (PDF)](https://fahchouch-mohammed.work/cv/CV_Fahchouch_Mohammed.pdf)  ·  [LinkedIn](https://www.linkedin.com/in/fahchchouch-mohammed/)  ·  [Email](mailto:fahchouchmd@gmail.com)

I'm a final-year student at EHEIM Oujda looking for a **4–6 month PFE internship starting in February 2027**. I build developer tools, backend services, and mobile apps with Java and TypeScript.

## [JobMa](https://github.com/fahchouchsm/jobma)

A React Native and Expo app for job seekers in Morocco. Filter openings by city and work mode, save offers, and track applications through interviews.

<a href="https://github.com/fahchouchsm/jobma">
  <picture>
    <source media="(max-width: 960px)" srcset="assets/jobma-mobile.png">
    <img width="100%" src="assets/jobma.png" alt="Dark JobMa design preview with a sample hybrid developer opening in Casablanca and its progress from application to interview.">
  </picture>
</a>

<sub>Dark mode concept with sample data. [View both screens](assets/jobma.png)</sub>

## [BetterGit](https://github.com/fahchouchsm/betterGit-desktop)

During my internship at CHU Mohammed VI in Oujda, I built a [Java Git engine](https://github.com/fahchouchsm/betterGit-core) and a [Tauri desktop client](https://github.com/fahchouchsm/betterGit-desktop). Drag files into staging, draft a commit message from the diff, or select a commit to see what changed.

<a href="https://github.com/fahchouchsm/betterGit-desktop/commit/f1cb26741cb3c1a0149ac2838e91a4e7558dfcda">
  <picture>
    <source media="(max-width: 960px)" srcset="assets/bettergit-compact.svg">
    <img width="100%" src="assets/bettergit-workbench.svg" alt="BetterGit Desktop commit history with matching code changes from f1cb267, 7dd9bf3, and 739b77e.">
  </picture>
</a>

## [Smart City](https://github.com/fahchouchsm/auth-gateway-springboot)

I built AuthGateway in Spring Boot to authenticate requests for four city services. It checks the JWT, matches the request path, and passes the user's ID and role to the right service.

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

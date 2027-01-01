# Mohammed Fahchouch

**Software engineering student at EHEIM Oujda** working on backend systems, developer tools, and full-stack applications. Seeking a 4–6 month PFE internship from February 2027.

[Visit my portfolio](https://fahchouch-mohammed.work) · [LinkedIn](https://www.linkedin.com/in/fahchchouch-mohammed) · [Email](mailto:fahchouchmd@gmail.com)

<a href="https://fahchouch-mohammed.work"><img width="100%" src="assets/portfolio-home.png" alt="Homepage of Mohammed Fahchouch's portfolio, with links to projects, experience, and his résumé"></a>

## Selected work

### BetterGit

One Git tooling suite with a Java engine for repository operations and a desktop workspace for exploring history.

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

### [Auth Gateway](https://github.com/fahchouchsm/auth-gateway-springboot)

A Spring Boot gateway that validates JWTs, checks access, and routes requests to microservices by URL prefix.

```mermaid
flowchart LR
    Client["API client"] -->|Request with JWT| Gateway["Gateway · Validate token and check access"]
    Gateway -->|Route by URL prefix| Service["Internal service"]
```

### [CasaChores](https://github.com/fahchouchsm/CasaChores)

A TypeScript marketplace for home services. Search by city and category, compare local providers, and request a booking.

<a href="https://github.com/fahchouchsm/CasaChores"><img width="100%" src="assets/casachores-search.png" alt="CasaChores service search with city and category filters and provider results"></a>

## Core stack

- **Backend:** Java 21, Spring Boot, C# / .NET, Node.js, Python
- **Frontend & desktop:** TypeScript, React, Next.js, Tauri
- **Data & tooling:** PostgreSQL, MySQL, Docker, CI/CD, Playwright, SonarQube

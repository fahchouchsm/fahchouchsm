# Mohammed Fahchouch

I work on developer tools and distributed systems in Java and TypeScript. I'm in my final year at EHEIM Oujda and looking for a **4–6 month PFE internship starting in February 2027**.

[Portfolio](https://fahchouch-mohammed.work) · [CV](https://fahchouch-mohammed.work/cv/CV_Fahchouch_Mohammed.pdf) · [LinkedIn](https://www.linkedin.com/in/fahchchouch-mohammed/) · [Email](mailto:fahchouchmd@gmail.com)

## BetterGit

I built [Desktop](https://github.com/fahchouchsm/betterGit-desktop) and [Core](https://github.com/fahchouchsm/betterGit-core) during my internship at CHU Mohammed VI in Oujda.

```text
React + TypeScript
  └─ Tauri (Rust)
     ├─ Git CLI
     └─ Java Core
```

The [TypeScript bridge](https://github.com/fahchouchsm/betterGit-desktop/blob/main/src/lib/bridge.ts) invokes [Rust commands](https://github.com/fahchouchsm/betterGit-desktop/blob/main/src-tauri/src/lib.rs). Rust calls Git directly for status, diffs and staging. For commit documentation, it runs a [Java entry point](https://github.com/fahchouchsm/betterGit-core/tree/main/src/main/java/io/fahchouchsm/betterGitCore/api) and parses JSON from stdout.

## [Smart City](https://github.com/Mouhammed2/smart-city)

I built [AuthGateway](https://github.com/fahchouchsm/auth-gateway-springboot) with Spring Cloud Gateway MVC. The [JWT filter](https://github.com/fahchouchsm/auth-gateway-springboot/blob/main/src/main/java/ehei/pfa/authGetway/filters/JwtAuthFilter.java) authenticates protected requests. [GatewayConfig](https://github.com/fahchouchsm/auth-gateway-springboot/blob/main/src/main/java/ehei/pfa/authGetway/config/GatewayConfig.java) matches a [path prefix](https://github.com/fahchouchsm/auth-gateway-springboot/blob/main/src/main/resources/microservices.json) and forwards `X-User-Id` and `X-User-Role` to the service.

```text
AuthGateway
├─ /api/city/    FixMyCity
├─ /api/event/   EventsHandler
├─ /api/busway/  BusWay
└─ /api/jobs/    JobFinder
```

My work in the shared repository covers [session expiry and return URLs](https://github.com/Mouhammed2/smart-city/pull/1) and [Docker and Nginx configuration](https://github.com/Mouhammed2/smart-city/pull/2). The [FixMyCity API](https://github.com/fahchouchsm/fixmycity) uses ASP.NET Core, EF Core and SQL Server.

## [JobMa](https://github.com/fahchouchsm/jobma)

The React Native app uses Expo Router. The [jobs service](https://github.com/fahchouchsm/jobma/blob/main/services/jobs-service.ts) can render the first page from [AsyncStorage](https://github.com/fahchouchsm/jobma/blob/main/lib/cache.ts) while it refreshes the feed over HTTP. The feed goes stale after 10 minutes. Offer details use a 100-entry LRU cache with a 30-minute TTL.

The [mapper](https://github.com/fahchouchsm/jobma/blob/main/services/offer-mapper.ts) converts both cached and fresh API responses from `Offer` to `JobListing`, so the screens use the same type either way.

## [CasaChores](https://github.com/fahchouchsm/CasaChores)

The React client calls a [Node.js and Express API](https://github.com/fahchouchsm/CasaChores/blob/master/server/app.js) over HTTP. For chat, the [client components](https://github.com/fahchouchsm/CasaChores/tree/master/client/src/components/chat) post messages to `/chat/send/msg` and fetch history from `/chat/get/history/:user`. The [chat router](https://github.com/fahchouchsm/CasaChores/blob/master/server/router/events/chat.js) authenticates both requests and queries MongoDB through [Mongoose](https://github.com/fahchouchsm/CasaChores/blob/master/server/schema/chatSchema.js).

## [Remise](https://github.com/ahmedbouabdallaoui/Remise)

I contributed the [transaction endpoints](https://github.com/ahmedbouabdallaoui/Remise/commit/fca556411475232cba3114e4e37670217c5936b5) and [Spring JDBC repositories](https://github.com/ahmedbouabdallaoui/Remise/commit/02fcd00e778b5f6d3d076f96fd45609c357125cc). The service selects a discount rule by amount range, then stores the rule ID and the amounts before and after the discount.

## [Other engineering work](https://fahchouch-mohammed.work/#projets)

- **MySQL Compass** uses Electron and React for the UI and Node.js for database access. The test data generator sorts tables by foreign-key dependencies before inserting rows in batches.
- **ML pipeline** separates model training in Python from inference in a Dockerized FastAPI service.

## More repositories

- **Web** &nbsp; [Skillz Hire](https://github.com/fahchouchsm/Skillz_Hire) · [Monark](https://github.com/fahchouchsm/Monark-Ecom-Web-App) · [Club Sportif](https://github.com/fahchouchsm/clubSportifWeb) · [Oh Barber Dijon](https://github.com/fahchouchsm/Oh-Barber-DIJON) · [Portfolio](https://github.com/fahchouchsm/Portfolio)
- **Java** &nbsp; [Java2Diagram](https://github.com/fahchouchsm/Java2Diagram) · [JavaFX TCP Chat](https://github.com/fahchouchsm/ChatAppJavaTCP-JavaFX)
- **Language learning** &nbsp; [Le Défi Français](https://github.com/fahchouchsm/Le-Defi-Francais) · [TCF Coach](https://github.com/fahchouchsm/tcf-c1-trainer)
- **Devices** &nbsp; [Cold Chain IoT](https://github.com/fahchouchsm/espWeather) · [Ulauncher Bluetooth](https://github.com/fahchouchsm/ulauncher-bluetooth-manager-extention)

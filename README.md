<picture>
  <source media="(max-width: 600px)" srcset="assets/header-narrow.svg"/>
  <img src="assets/header.svg" width="100%" alt="Jose Hidalgo, software developer, backend and full-stack. CGI 2020, Android app for tire retailers. Etteplan 2022, test automation. twoday 2022, transport platform with 500,000 events a day. Eykon 2026, smart metering and a live device map. Now open to work, remote, hybrid or on-site."/>
</picture>

<br/>

I have more than five years of software development experience, most of it building production services and
web applications in **logistics, energy and IoT**. Three examples:

- **Transportation management system.** I built and owned a core microservice of a platform that carries
  more than 10,000 shipments and 500,000 events a day. Scala, Akka, Kafka, Cassandra, event sourcing and CQRS.
- **Smart metering platform.** As one of two developers, I built a live map of the device fleet, tested with
  300,000 devices, and the service that delivers data to clients every day. Java, Spring Boot, PostGIS and Angular.
- **Android app for tire retailers.** As a consultant for a global tire manufacturer, I worked in Java on the
  app that retailers used to browse catalogs and order tires.

I work on both the backend and the frontend, and I build desktop and mobile apps in my free time.

**Open to work:** software developer roles, backend or full-stack. Remote, hybrid or on-site.
US citizen and permanent resident of Finland, so I can work in both countries without sponsorship.
I speak English and Spanish natively.

<p>
  <a href="https://jhidalgo.dev/cv"><img src="https://img.shields.io/badge/CV-jhidalgo.dev-BD93F9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="CV"/></a>
  <a href="https://www.linkedin.com/in/jhidalgopalacios/"><img src="https://img.shields.io/badge/LinkedIn-jhidalgopalacios-0A66C2?style=for-the-badge" alt="LinkedIn"/></a>
  <a href="https://medium.com/@johidalgo04"><img src="https://img.shields.io/badge/Medium-@johidalgo04-44475A?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"/></a>
</p>

## Apps you can download

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/kurohige/ABPlayer"><img src="assets/runo.jpg" alt="The library screen in Runo for Windows"/></a>
      <h3><a href="https://github.com/kurohige/ABPlayer">Runo</a></h3>
      <p><img src="https://img.shields.io/github/v/release/kurohige/ABPlayer?style=flat-square&color=BD93F9&labelColor=282A36&label=release" alt="release"/> <img src="https://img.shields.io/github/downloads/kurohige/ABPlayer/total?style=flat-square&color=BD93F9&labelColor=282A36&label=downloads" alt="downloads"/> <img src="https://img.shields.io/github/stars/kurohige/ABPlayer?style=flat-square&color=BD93F9&labelColor=282A36&label=stars" alt="stars"/></p>
      <p>A free audiobook player for Windows, formerly ABPlayer. It keeps your place in step with your phone through your own Google Drive. The Android app is in testing.</p>
      <p>Rust, Tauri, Svelte and TypeScript, with Kotlin on Android. The repository holds the releases and the open-source code of ABPlayer 1.7.0.</p>
      <p><a href="https://runo.jhidalgo.dev">Visit the Runo website</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/kurohige/BdoLifeCompanion-Pub"><img src="assets/bdo-life-companion.jpg" alt="A trade route planned on the 3D map in BDO Life Companion"/></a>
      <h3><a href="https://github.com/kurohige/BdoLifeCompanion-Pub">BDO Life Companion</a></h3>
      <p><img src="https://img.shields.io/github/v/release/kurohige/BdoLifeCompanion-Pub?style=flat-square&color=BD93F9&labelColor=282A36&label=release" alt="release"/> <img src="https://img.shields.io/github/downloads/kurohige/BdoLifeCompanion-Pub/total?style=flat-square&color=BD93F9&labelColor=282A36&label=downloads" alt="downloads"/> <img src="https://img.shields.io/github/stars/kurohige/BdoLifeCompanion-Pub?style=flat-square&color=BD93F9&labelColor=282A36&label=stars" alt="stars"/></p>
      <p>A desktop companion for the game Black Desert Online, in English and Spanish. It plans routes on a 3D map, tracks sessions and warns you before a boss appears.</p>
      <p>Rust, Tauri, Svelte and TypeScript.</p>
    </td>
  </tr>
</table>

## Code you can read

| Project | What it is | Stack |
|---|---|---|
| [**blcms-ceqs**](https://github.com/kurohige/blcms-ceqs) | Reference implementation for my MSc thesis. Event-sourced aggregates, two bounded contexts, a cross-service event bus and an API gateway with circuit breaking. | Kotlin · http4k · Cassandra · Pulsar · PostgreSQL · Docker |
| [**mappoc-scala-vs-go**](https://github.com/kurohige/mappoc-scala-vs-go) | Architecture spike for a live map of 1 to 10 million devices. The same service in Scala and in Go over identical infrastructure, with k6 load-test scenarios. Benchmarks not run yet. | Scala 3 · Pekko HTTP · Go · Dapr · PostGIS · ClickHouse |
| [**envOptimizerMMO**](https://github.com/kurohige/envOptimizerMMO) | Windows tuning toolkit for games, with topology-aware CPU pinning. Each tweak is documented with its reason. | PowerShell |

My MSc thesis is **[Command Event Query Separation, A Framework for Modeling Scalable Services](https://urn.fi/URN:NBN:fi:amk-2025090124304)**
(JAMK University of Applied Sciences, 2025). CEQS is an architectural framework by Simo Roikonen that extends
CQRS and Clean Architecture by making events a primary part of the model. I built its first working reference
implementation, [blcms-ceqs](https://github.com/kurohige/blcms-ceqs), and analysed where modelling around
events helped and where it added cost.

## Stack

<table>
  <tr>
    <td><b>Languages</b></td>
    <td>
      <img src="https://img.shields.io/badge/Java-E76F00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/>
      <img src="https://img.shields.io/badge/Scala-DC322F?style=flat-square&logo=scala&logoColor=white" alt="Scala"/>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
      <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"/>
      <img src="https://img.shields.io/badge/SQL-44475A?style=flat-square" alt="SQL"/>
    </td>
  </tr>
  <tr>
    <td><b>Backend</b></td>
    <td>
      <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"/>
      <img src="https://img.shields.io/badge/Akka-15A9CE?style=flat-square" alt="Akka"/>
      <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"/>
      <img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka"/>
      <img src="https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white" alt="GraphQL"/>
      <img src="https://img.shields.io/badge/Dapr-0D2192?style=flat-square&logo=dapr&logoColor=white" alt="Dapr"/>
      <img src="https://img.shields.io/badge/Play-92D13D?style=flat-square" alt="Play"/>
      <img src="https://img.shields.io/badge/Lagom-44475A?style=flat-square" alt="Lagom"/>
      <img src="https://img.shields.io/badge/http4s-44475A?style=flat-square" alt="http4s"/>
      <img src="https://img.shields.io/badge/REST-44475A?style=flat-square" alt="REST"/>
      <img src="https://img.shields.io/badge/gRPC-44475A?style=flat-square" alt="gRPC"/>
    </td>
  </tr>
  <tr>
    <td><b>Frontend</b></td>
    <td>
      <img src="https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white" alt="Angular"/>
      <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"/>
      <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/>
    </td>
  </tr>
  <tr>
    <td><b>Data</b></td>
    <td>
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
      <img src="https://img.shields.io/badge/PostGIS-336791?style=flat-square" alt="PostGIS"/>
      <img src="https://img.shields.io/badge/Cassandra-1287B1?style=flat-square&logo=apachecassandra&logoColor=white" alt="Cassandra"/>
      <img src="https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white" alt="Elasticsearch"/>
      <img src="https://img.shields.io/badge/MongoDB_Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB Atlas"/>
    </td>
  </tr>
  <tr>
    <td><b>Delivery</b></td>
    <td>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
      <img src="https://img.shields.io/badge/GCP-4285F4?style=flat-square" alt="GCP"/>
      <img src="https://img.shields.io/badge/Azure_Event_Hub-0078D4?style=flat-square" alt="Azure Event Hub"/>
      <img src="https://img.shields.io/badge/CI/CD-44475A?style=flat-square" alt="CI/CD"/>
    </td>
  </tr>
  <tr>
    <td><b>AI tools</b></td>
    <td>
      <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code"/>
      <img src="https://img.shields.io/badge/Cursor-000000?style=flat-square&logo=cursor&logoColor=white" alt="Cursor"/>
      <img src="https://img.shields.io/badge/Codex-44475A?style=flat-square" alt="Codex"/>
    </td>
  </tr>
  <tr>
    <td><b>Personal projects</b></td>
    <td>
      <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust"/>
      <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin"/>
      <img src="https://img.shields.io/badge/Svelte-FF3E00?style=flat-square&logo=svelte&logoColor=white" alt="Svelte"/>
      <img src="https://img.shields.io/badge/Tauri-24C8DB?style=flat-square&logo=tauri&logoColor=white" alt="Tauri"/>
    </td>
  </tr>
</table>

## Activity

<img src="https://streak-stats.demolab.com/?user=kurohige&theme=dracula&hide_border=true" alt="GitHub contribution totals and streaks for kurohige"/>

<sub>Most of my recent commits are in private repositories. I am happy to walk through any of it in a conversation.</sub>

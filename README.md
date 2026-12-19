 <div align="center">

<img src="assets/header.svg" alt="Sanio Luke Sebastian, Java Backend Engineer" width="100%">

<br>

[![Portfolio](https://img.shields.io/badge/Portfolio-visit-C8643C?style=for-the-badge&logo=firebase&logoColor=white)](https://my-portfolio-5cb08.web.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-connect-8FA98A?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sanio-luke-sebastian-7b48921b0)
[![Email](https://img.shields.io/badge/Email-say%20hello-F2A65A?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sanioluke00@gmail.com)
![Location](https://img.shields.io/badge/Bengaluru-India-3B2A20?style=for-the-badge&logo=googlemaps&logoColor=white)

</div>

<img src="assets/divider.svg" alt="" width="100%">

## ☕ A little about me

Java Backend Engineer with **3+ years of professional experience** building scalable, secure and high-performance applications across **enterprise telecom products and application development**.

My journey spans Android application development, backend engineering and distributed systems. I specialise in Java, Spring Boot and microservices, translating business requirements into production-ready solutions through system analysis, development, performance optimisation and production support.

Currently working at **6D Technologies**, contributing to its enterprise Telecom Inventory & Asset Resource Management (ARM) platform for international clients, including **Etisalat UAE**.

I enjoy understanding complex systems, solving engineering challenges and building reliable software that delivers measurable business value.

<img src="assets/divider.svg" alt="" width="100%">

## 🌿 Where I work

**Software Engineer · 6D Technologies, Bengaluru** · *Mar 2024 – Present*

Working on an enterprise Telecom Inventory & Asset Resource Management (ARM) platform, a major product module supporting large-scale telecom operations for international clients, including Etisalat UAE.

- 🧱 Develop and maintain **Java 17/21, Spring Boot and Spring Data JPA microservices** for enterprise telecom inventory management.
- 📨 Implement **event-driven architectures** using Apache Kafka, consumer groups, partitioning and dead-letter queues.
- ⚙️ Build and optimise **Spring Batch processing pipelines** handling large datasets, alongside asynchronous processing and concurrency management.
- 🗄️ Work with **Oracle, PostgreSQL and MySQL**, optimising complex SQL queries, indexes, transactions and data access.
- 🚀 Develop secure REST APIs and service integrations using Spring Security, JWT and OAuth2.
- 📊 Investigate production behaviour using **Prometheus, Grafana and ELK**, analysing application logs, metrics and operational data.
- 🚢 Support deployments and delivery workflows using Docker, Kubernetes/OpenShift, Maven and GitLab CI/CD.
- 🛟 Handle production incidents, root-cause analysis, performance tuning, hotfixes and release support within SLA requirements.
- 🤝 Collaborate with product owners, business analysts, QA engineers and client stakeholders in Agile Scrum teams.

**Android & Backend Developer · ItsDigitalEra Marketing Solutions** · *Sep 2023 – Feb 2024*

Worked on building native mobile applications and backend services, contributing across the application development lifecycle.

- 📱 Developed native Android applications using Java/Kotlin and Android development frameworks.
- ⚙️ Designed and implemented Java Spring Boot backend services and REST APIs.
- 🔗 Integrated mobile application interfaces with backend microservices and APIs.
- 🏗️ Contributed to building application functionality from scratch, covering frontend implementation, backend development and database integration.
- 🧩 Worked across application components to deliver end-to-end features and functional mobile solutions.

### What that delivered

<img src="assets/impact.svg" alt="Impact: about 40% faster batch runs, 25%+ lower DB latency, 20 to 35% quicker API responses, 30%+ less deployment effort" width="100%">

<img src="assets/divider.svg" alt="" width="100%">

## 🎨 My craft, through a UX lens

Good backend work is a user experience too. This is how I think about it:

<img src="assets/philosophy.svg" alt="Clarity, Speed, Resilience, Empathy" width="100%">

<img src="assets/divider.svg" alt="" width="100%">

## 📊 Experience at a glance

Live graphs, drawn from the numbers on my resume.

### Where my skills sit

```mermaid
%%{init: {'theme':'base','themeVariables':{'pie1':'#C8643C','pie2':'#F2A65A','pie3':'#8FA98A','pie4':'#E3B7A0','pie5':'#B9A3C9','pie6':'#E8C26A','pie7':'#7A5C4A','pieTitleTextSize':'18px','pieSectionTextColor':'#3B2A20','pieStrokeColor':'#FFF4E3','pieOuterStrokeColor':'#FBDDBF','fontFamily':'Georgia, serif'}}}%%
pie showData title Skills by domain (from my resume)
    "Backend & Distributed Systems" : 11
    "Databases & Data Modelling" : 8
    "Testing, Quality & Tuning" : 8
    "DevOps & Cloud" : 7
    "API & Integration" : 6
    "Messaging & Streaming" : 5
    "Tools & Agile" : 5
```

### What I've moved the needle on

```mermaid
%%{init: {'theme':'base','themeVariables':{'xyChart':{'backgroundColor':'#FFF4E3','titleColor':'#3B2A20','xAxisLabelColor':'#3B2A20','xAxisTitleColor':'#7A5C4A','xAxisTickColor':'#7A5C4A','xAxisLineColor':'#7A5C4A','yAxisLabelColor':'#3B2A20','yAxisTitleColor':'#7A5C4A','yAxisTickColor':'#7A5C4A','yAxisLineColor':'#7A5C4A','plotColorPalette':'#C8643C'}}}}%%
xychart-beta
    title "Measured improvements delivered (%, low end of each stated range)"
    x-axis ["Batch speed", "DB latency", "API response", "Deploy effort"]
    y-axis "Improvement (%)" 0 --> 50
    bar [40, 25, 20, 30]
```

### How a typical system of mine fits together

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#FBDDBF','primaryTextColor':'#3B2A20','primaryBorderColor':'#C8643C','lineColor':'#7A5C4A','secondaryColor':'#E3EBDD','tertiaryColor':'#FFF4E3','fontFamily':'Georgia, serif'}}}%%
flowchart LR
    C([Client]) --> A[Spring Boot REST API]
    A <--> R[(Redis cache)]
    A --> D[(Oracle / PostgreSQL / MySQL)]
    A -- events --> K{{Kafka topic}}
    K --> W1[Consumer group]
    W1 -- fails --> Q[[Dead letter queue]]
    B[Spring Batch jobs] --> D
    G[GitLab CI] -. deploys .-> O[Docker on Kubernetes / OpenShift]
    O -.- A
```

### The areas I live in

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#FBDDBF','primaryTextColor':'#3B2A20','primaryBorderColor':'#C8643C','lineColor':'#C8643C','secondaryColor':'#E3EBDD','tertiaryColor':'#FFF4E3'}}}%%
mindmap
  root((Sanio))
    Backend craft
      Java and Spring Boot
      Microservices
      Concurrency
    Event driven
      Apache Kafka
      Consumer groups
      Dead letter queues
    Data
      Oracle
      PostgreSQL
      Redis caching
    Delivery
      Docker and Kubernetes
      GitLab CI/CD
      Production support
    Application development
      Native Android
      Java and Kotlin
      REST API integration
    Always learning
      Autonomous AI agents
      Flutter
      UI/UX thinking
```

### My journey so far

```mermaid
%%{init: {'theme':'base','themeVariables':{'cScale0':'#C8643C','cScale1':'#F2A65A','cScale2':'#8FA98A','cScale3':'#E3B7A0','cScale4':'#B9A3C9','cScaleLabel0':'#ffffff','cScaleLabel1':'#3B2A20','cScaleLabel2':'#ffffff','cScaleLabel3':'#3B2A20','cScaleLabel4':'#ffffff'}}}%%
timeline
    title My journey
    2006 - 2016 : Secondary School Education (1st - 10th) : SSC – 85%
    2016 - 2018 : Higher Secondary Education (11th - 12th) : HSC – 67%
    2018 - 2021 : Bachelor of Science in Information Technology (BSc IT) : St. Xavier's College Autonomous, Mumbai : University of Mumbai : 8.4 CGPA
    2021 - 2023 : Master of Computer Applications (MCA) : Amal Jyothi College of Engineering Autonomous : APJ Abdul Kalam Technological University (KTU) : 8.3 CGPA
    Sep 2023 - Feb 2024 : Android & Backend Developer : ItsDigitalEra Marketing Solutions : Native Android applications and Spring Boot backend development
    Mar 2024 - Present : Software Engineer : 6D Technologies : Telecom Product Engineering – ARM : Spring Boot microservices for international clients including Etisalat UAE
```

<img src="assets/divider.svg" alt="" width="100%">

## 🧰 The toolbox

<img src="assets/stack.svg" alt="Tech stack: Backend, Messaging, Data, DevOps, Quality, Tools" width="100%">

<img src="assets/divider.svg" alt="" width="100%">

## 🪴 Things I've built

| | Project | What it is | Built with |
|---|---|---|---|
| ⚡ | [**Enerlytics**](https://github.com/SanioLuke/Enerlytics-Energy-Consumption-Carbon-Intelligence-Platform) | Energy consumption & carbon intelligence platform: JWT authentication, RBAC, multi-tenant organisations, meter lifecycle APIs and a Kafka telemetry simulator | Java 21 · Spring Boot 3 · Kafka · PostgreSQL · Redis · Angular · Docker |
| 📖 | [**poem-api**](https://github.com/SanioLuke/poem-api) | Public API serving Hindi poets and their poems | JavaScript · REST |
| 🛒 | [**Mini-Ordering-App**](https://github.com/SanioLuke/Mini-Ordering-App-Room-Database-) | Grocery ordering Android application with Room database | Java · Android |
| 📰 | [**NewsByte**](https://github.com/SanioLuke/NewsByte) | News application integrating public APIs to retrieve the latest stories | Java · Android |

## 🎓 Education & credentials

- **Master of Computer Applications (MCA)** – APJ Abdul Kalam Technological University (KTU), 2021–2023 · 8.3 CGPA
- **Bachelor of Science in Information Technology (BSc IT)** – St. Xavier's College, Mumbai, University of Mumbai, 2018–2021 · 8.4 CGPA
- **Higher Secondary Certificate (HSC)** – 2018 · 67%
- **Secondary School Certificate (SSC)** – 2015 · 85%
- **Oracle Java Foundations: Training and Assessment** · 2026
- **Programming in Java**, NPTEL · Authorised by IIT Kharagpur

<br>

<img src="assets/footer.svg" alt="Let's build something warm and reliable" width="100%">

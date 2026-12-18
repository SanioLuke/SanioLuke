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

Java backend engineer with nearly **3 years** of experience building scalable, secure and high-performance services for **enterprise telecom products**. I turn real customer requirements into production-grade microservices: analysing impact, estimating honestly, implementing change requests, tuning performance and standing by the release when it matters.

I work in Agile Scrum teams alongside client stakeholders, product owners, business analysts and QA, and I care about the experience of everyone who touches a system: the users, the integrators and the on-call engineer.

<img src="assets/divider.svg" alt="" width="100%">

## 🌿 Where I work

**Software Engineer · 6D Technologies, Bengaluru** · *Mar 2024 – Present*
Inventory & Asset Resource Management (ARM) platform for **Etisalat UAE**, a large-scale telecom product used by enterprise customers.

- 🧱 Design **microservices** with Java, Spring Boot and JPA/Hibernate for distributed telecom inventory
- 📨 Build **event-driven** flows on Apache Kafka with partitioning, consumer groups and DLQs
- ⚙️ Run **Spring Batch** pipelines over 10K–200K records, plus thread pools and executors for backend throughput
- 🗄️ Tune **Oracle, PostgreSQL and MySQL** queries, indexes and caching
- 🚢 Ship via **Docker, Kubernetes/OpenShift**, Maven and GitLab CI
- 🛟 Support **production releases**: hotfixes, incident investigation and war-room troubleshooting, always against SLAs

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
    G[GitLab CI/CD] -. deploys .-> O[Docker on Kubernetes / OpenShift]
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
    Always learning
      Android
      Flutter
      UI/UX thinking
```

### My journey so far

```mermaid
%%{init: {'theme':'base','themeVariables':{'cScale0':'#C8643C','cScale1':'#F2A65A','cScale2':'#8FA98A','cScale3':'#E3B7A0','cScaleLabel0':'#ffffff','cScaleLabel1':'#3B2A20','cScaleLabel2':'#ffffff','cScaleLabel3':'#3B2A20'}}}%%
timeline
    title My journey
    2021 - 2023 : MCA, Amal Jyothi College of Engineering : 8.3 CGPA
    Mar 2024 : Joined 6D Technologies as Software Engineer : Etisalat UAE ARM platform
    2024 - Now : Microservices, Kafka, Spring Batch : Performance tuning and production support
    2026 : Oracle Java Foundations certified
```

<img src="assets/divider.svg" alt="" width="100%">

## 🧰 The toolbox

<img src="assets/stack.svg" alt="Tech stack: Backend, Messaging, Data, DevOps, Quality, Tools" width="100%">

<img src="assets/divider.svg" alt="" width="100%">

## 🪴 Things I've built

| | Project | What it is | Built with |
|---|---|---|---|
| ⚡ | [**Enerlytics**](https://github.com/SanioLuke/Enerlytics-Energy-Consumption-Carbon-Intelligence-Platform) | Energy consumption & carbon intelligence platform: JWT auth, RBAC, multi-tenant organisations, meter lifecycle APIs and a Kafka telemetry simulator | Java 21 · Spring Boot 3 · Kafka · PostgreSQL · Redis · Angular · Docker |
| 📖 | [**poem-api**](https://github.com/SanioLuke/poem-api) | Public API serving Hindi poets and their poems | JavaScript · REST |
| 🛒 | [**Mini-Ordering-App**](https://github.com/SanioLuke/Mini-Ordering-App-Room-Database-) | Grocery ordering Android app with a Room database | Java · Android |
| 📰 | [**NewsByte**](https://github.com/SanioLuke/NewsByte) | News app that pulls the latest stories from public APIs | Java · Android |

## 🎓 Learning & credentials

- **MCA**, Amal Jyothi College of Engineering (APJ Abdul Kalam Technological University), 2021–2023 · 8.3 CGPA
- **Oracle Java Foundations: Training and Assessment** · 2026
- **Programming in Java**, NPTEL, authorised by IIT Kharagpur

<br>

<img src="assets/footer.svg" alt="Let's build something warm and reliable" width="100%">

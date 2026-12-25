# Télico Oliveira

**Backend Developer · Java & Spring Boot · DevOps & Cloud · MSc in Mathematics**

Mossoró, Brazil · Open to remote backend, infrastructure and cloud support roles

[Portfolio](https://telicooliveira.com.br) · [LinkedIn](https://www.linkedin.com/in/télico-oliveira-silva-filho-7a32b4298) · [EduTrack](https://github.com/telicoscience/EduTrack-Microservices) · [DevOps Labs](https://github.com/telicoscience/devops-labs-docker-k8s)

I teach mathematics and work part-time in DevOps/SRE. My infrastructure work includes administering Linux servers, configuring reverse proxies and troubleshooting Docker deployments on virtual private servers. I hold a master's degree in Mathematics and am pursuing a teaching degree in Computing.

## Featured project · [EduTrack](https://github.com/telicoscience/EduTrack-Microservices)

As a teacher, I need to be able to correct a draft grade without notifying a family. That distinction shapes how I build **EduTrack**, my educational software project. The grade service publishes an event when a grade is released. A separate notification service uses the event ID to prevent duplicate processing.

[![EduTrack web dashboard](https://raw.githubusercontent.com/telicoscience/EduTrack-Microservices/main/screenshot/frontend-dashboard.png)](https://github.com/telicoscience/EduTrack-Microservices)

```mermaid
flowchart LR
    A[Grade service] -->|grade.published| B[RabbitMQ]
    B --> C[Notification service]
    C --> D[(Notification database)]
    C -. After retries fail .-> E[Dead-letter queue]
```

| Engineering question | Implementation |
| --- | --- |
| Who owns each record? | Six Java 21 and Spring Boot services, each with its own PostgreSQL database. |
| Who can see a grade? | JWT authentication, role checks and resource ownership checks on the server. |
| What if processing fails? | Exponential backoff and a dead-letter queue for messages that exhaust their retries. |
| How can I run it locally? | A Bash launcher starts the databases, RabbitMQ, services and clients. |

[Read the messaging design](https://github.com/telicoscience/EduTrack-Microservices/blob/main/docs/messaging-and-notifications.md) · [Inspect the launcher](https://github.com/telicoscience/EduTrack-Microservices/blob/main/scripts/edutrack.sh) · [Explore the gradebook](https://github.com/telicoscience/EduTrack-Microservices/blob/main/screenshot/frontend-gradebook.png)

## More projects

| Repository | What to look for |
| --- | --- |
| [DevOps Labs](https://github.com/telicoscience/devops-labs-docker-k8s) | Reproduce a service outage with Docker Compose, diagnose it and verify recovery. |
| [Flask REST API](https://github.com/telicoscience/rest-api-flask) | Python backend development and REST endpoint organization. |
| [Linear Algebra](https://github.com/telicoscience/linear-algebra) | Explore text similarity by turning documents into bag-of-words vectors. |

## Tools I use

- **Infrastructure** · Linux, Bash, Docker, Docker Compose, Git
- **Backend and data** · Java 21, Spring Boot, Python, Flask, PostgreSQL, RabbitMQ
- **Web and mobile projects** · JavaScript, React, React Native, Expo

## What I'm studying next

I'm exploring Kubernetes, CI/CD and observability. The question driving my distributed systems studies is how to detect a stalled consumer before users notice missing notifications.

# Télico Oliveira

**Backend Developer · Java & Spring Boot · DevOps & Cloud · MSc in Mathematics**

Mossoró, Brazil · Open to remote backend, infrastructure and cloud support roles

[Portfolio](https://telicooliveira.com.br) · [LinkedIn](https://www.linkedin.com/in/télico-oliveira-silva-filho-7a32b4298) · [Python DevOps Lab](https://github.com/telicoscience/devops-lab-python-flask) · [Kubernetes Lab](https://github.com/telicoscience/devops-labs-docker-k8s) · [EduTrack](https://github.com/telicoscience/EduTrack-Microservices)

I teach mathematics and work part-time in DevOps/SRE. My infrastructure work includes administering Linux servers, configuring reverse proxies and troubleshooting Docker deployments on virtual private servers. I hold a master's degree in Mathematics and am pursuing a teaching degree in Computing.

## Featured lab · [Python DevOps — Flask, Vercel and AWS](https://github.com/telicoscience/devops-lab-python-flask)

**How do I know a release is ready?** I use a small Flask API to explore that question from the test suite to the container runtime. The greeting endpoint can respond even when the database is unreachable. A request for user records exercises the data layer as well. Today, the Vercel Flask entrypoint and the local mocked pytest suite are working; the AWS ECR/ECS Fargate delivery path is planned (not in production).

| Review the evidence | What I found |
| --- | --- |
| [Python tests](https://github.com/telicoscience/devops-lab-python-flask/blob/main/tests/test_application.py) | All three tests passed together, yet one lookup failed in isolation. The test depended on a record created earlier. |
| [Docker Compose](https://github.com/telicoscience/devops-lab-python-flask/blob/main/docker-compose.yml) | A source bind mount makes local development convenient and leaves the standalone image to be verified separately. |
| [AWS delivery workflow](https://github.com/telicoscience/devops-lab-python-flask/blob/main/.github/workflows/main.yml) | The workflow targets ECR and ECS Fargate. The Flask listener and task definition specify different ports. Fixing that is a release prerequisite. |

[Run the local demo](https://github.com/telicoscience/devops-lab-python-flask#local-demo) · [Engineering log](https://github.com/telicoscience/devops-lab-python-flask/blob/main/docs_build-log.md) · [Release roadmap](https://github.com/telicoscience/devops-lab-python-flask/issues/1)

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
| [Kubernetes Troubleshooting Lab](https://github.com/telicoscience/devops-labs-docker-k8s) | Start with an Nginx outage in Docker Compose. The first Kubernetes startup-failure exercise is in design. |
| [Linear Algebra](https://github.com/telicoscience/linear-algebra) | Explore text similarity by turning documents into bag-of-words vectors. |

## Tools I use

- **Infrastructure** · Linux, Bash, Docker, Docker Compose, Git
- **Backend and data** · Java 21, Spring Boot, Python, Flask, PostgreSQL, RabbitMQ
- **Web and mobile projects** · JavaScript, React, React Native, Expo

## What I'm studying next

I'm exploring Kubernetes, CI/CD and observability. The question driving my distributed systems studies is how to detect a stalled consumer before users notice missing notifications.

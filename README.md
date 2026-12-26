# Télico Oliveira

**DevOps & Backend Engineering** · Mossoró, Brazil · Open to remote roles

[Portfolio](https://telicooliveira.com.br) · [LinkedIn](https://www.linkedin.com/in/télico-oliveira-silva-filho-7a32b4298) · [EduTrack](https://github.com/telicoscience/EduTrack-Microservices) · [Python DevOps Lab](https://github.com/telicoscience/devops-lab-python-flask) · [Kubernetes Lab](https://github.com/telicoscience/devops-labs-docker-k8s)

I work part-time in DevOps/SRE and teach mathematics. I administer Linux servers, configure reverse proxies and troubleshoot Docker deployments on VPS hosts. In my own projects, I build Java services with Spring Boot and use Python to test how applications behave when dependencies fail.

I hold an MSc in Mathematics and am pursuing a teaching degree in Computing.

## [EduTrack](https://github.com/telicoscience/EduTrack-Microservices) · Grade publication and notifications

As a teacher, I often need to correct a grade before sharing it. In EduTrack, I modelled grade creation and publication as separate events. Here's how a `grade.published` event reaches the notification service.

```mermaid
flowchart LR
    A[Grade service] -->|grade.published| B[RabbitMQ]
    B --> C[Notification service]
    C --> D[(Notification database)]
    C -. After retries fail .-> E[Dead-letter queue]
```

The consumer checks the event ID so that redelivery doesn't create a second notification. Failed attempts use exponential backoff. Once retries run out, RabbitMQ routes the message to a dead-letter queue.

- **Data ownership** · Six Java 21 and Spring Boot services each own a PostgreSQL database.
- **Access control** · The backend validates JWTs and checks roles and resource ownership.
- **Local setup** · A Bash launcher starts the databases, RabbitMQ, services and clients.

[Read the messaging design](https://github.com/telicoscience/EduTrack-Microservices/blob/main/docs/messaging-and-notifications.md) · [Inspect the launcher](https://github.com/telicoscience/EduTrack-Microservices/blob/main/scripts/edutrack.sh) · [Explore the gradebook](https://github.com/telicoscience/EduTrack-Microservices/blob/main/screenshot/frontend-gradebook.png)

<details>
<summary>View the EduTrack dashboard</summary>

[![EduTrack web dashboard](https://raw.githubusercontent.com/telicoscience/EduTrack-Microservices/main/screenshot/frontend-dashboard.png)](https://github.com/telicoscience/EduTrack-Microservices)

</details>

## [Python DevOps Lab](https://github.com/telicoscience/devops-lab-python-flask) · Testing a Flask release

The greeting endpoint can return HTTP 200 while MongoDB is down. A user lookup tests the database connection too. I used that difference to investigate what a passing test suite and a running container actually prove.

| Check | Finding |
| --- | --- |
| [Python tests](https://github.com/telicoscience/devops-lab-python-flask/blob/main/tests/test_application.py) | All three tests passed together, yet one lookup failed in isolation. The test depended on a record created earlier. |
| [Docker Compose](https://github.com/telicoscience/devops-lab-python-flask/blob/main/docker-compose.yml) | Compose mounts the local source tree, so I still need to test the image on its own. |
| [AWS delivery workflow](https://github.com/telicoscience/devops-lab-python-flask/blob/main/.github/workflows/main.yml) | The workflow targets ECR and ECS Fargate. The Flask listener and task definition specify different ports. Fixing that is a release prerequisite. |

The Vercel entrypoint and local mocked pytest suite work. The AWS deployment is planned.

[Run the local demo](https://github.com/telicoscience/devops-lab-python-flask#local-demo) · [Engineering log](https://github.com/telicoscience/devops-lab-python-flask/blob/main/docs_build-log.md) · [Release roadmap](https://github.com/telicoscience/devops-lab-python-flask/issues/1)

## Troubleshooting and applied mathematics

- **[Nginx outage lab](https://github.com/telicoscience/devops-labs-docker-k8s)** · [Follow the runbook](https://github.com/telicoscience/devops-labs-docker-k8s/blob/main/labs/01-http-outage/README.md) to reproduce an HTTP outage in Docker Compose, inspect container status and logs, and verify recovery with `curl`. A Kubernetes startup failure is the next planned exercise.
- **[Text search with linear algebra](https://github.com/telicoscience/linear-algebra)** · I implemented bag-of-words vectors and cosine similarity in Python to rank documents against a query.

## Tools I use

- **Infrastructure** · Linux, Bash, Docker, Docker Compose, Git
- **Backend and data** · Java 21, Spring Boot, Python, Flask, PostgreSQL, RabbitMQ
- **Web and mobile projects** · JavaScript, React, React Native, Expo

**Current focus** · I'm studying Kubernetes, CI/CD and observability. My next question for EduTrack is how to detect a stalled RabbitMQ consumer before users notice missing notifications.

---
title: Work Experience
experiences:
  - company: "Ardecs"
    company_url: "https://www.ardecs.com/?lang=ru"
    customer: "Outstaffing"
    role: "Lead Software Engineer"
    description: "Development of digital services for small and micro businesses"
    startDate: "January 2023"
    endDate: "Present"
    content: |
      Development and maintenance of services that simplify operations for small businesses (certificate requests, issuing electronic powers of attorney).
      Technical management of a team of 4: forming the technical backlog, conducting interviews and assessments, designing and reviewing solutions, tracking metrics against technical standards
    keyAchievements:
      - Migration to the latest Java versions (Java 8/11 -> Java 21/25)
      - Curated and partially drove the process of splitting a large shared module into separate modules
      - Wrote and maintained part of the Ansible scripts used to deploy applications to environments
      - Conducted technical interviews for new candidates and mentored colleagues. Held 60+ Middle/Senior-level candidate interviews over a year and a half. Onboarded two people
      - Migrated part of the services from Mesos to Kubernetes as part of the bank-wide move to Kubernetes
    technologiesUsed:
      - Java 21
      - Spring Boot
      - Kubernetes
      - Ansible
      - Mongo DB

  - company: "Ardecs"
    company_url: "https://www.ardecs.com/?lang=ru"
    role: "Lead Software Engineer"
    description: "A small project implementing an audio transcription service"
    startDate: "August 2025"
    endDate: "October 2025"
    content: |
      A startup-style project. An audio transcription service that sends the resulting text for indexing into a vector database for subsequent RAG
    keyAchievements:
      - Implemented a FastAPI service for receiving and storing audio recordings
      - Implemented a transcription microservice using a local Whisper model (via the whisperx library)
      - Built a simple RAG based on PGVector and LangGraph
    technologiesUsed:
      - Python 3
      - FastAPI
      - PGVector
      - Docker
      - Whisper

  - company: "Ardecs"
    company_url: "https://www.ardecs.com/?lang=ru"
    customer: "Outstaffing"
    role: "Lead Software Engineer"
    description: "Development of a caching layer on top of a bank's core banking system (ABS)"
    startDate: "September 2020"
    endDate: "January 2023"
    content: |
      A project for one of the large banks in Russia. The main goal of the project was optimizing the performance of the bank's automated banking system (ABS).
      The system itself is quite legacy, with all business logic written in various dialects of the IBM RPG language. As part of the project,
      the architects decided to separate read/write flows and build a global layer on top of the ABS.
      Essentially, CQRS at a large scale. All write operations went directly to the ABS.
      High-load read operations were routed to the new system. The developed system implemented exactly the same calculation
      algorithms as in the ABS, but in Java and with a microservices approach.
    keyAchievements:
      - |
        Design and development of microservices together with analysts and architects
          - MongoDB + Spring Boot
          - Apache Kafka - for transferring data from DB2 to Mongo
          - Developing services for IBM WebSphere to seamlessly integrate our system with consumer systems
      - |
        Simplifying the development process
          - Creating shared libraries used across several projects within the organization
          - Building a microservice generator based on groovy and mustache templates
      - Conducted technical interviews for new candidates and mentored colleagues
      - Introduced aggregation pipelines (Mongo), which allowed moving part of the complex aggregation logic to the DB level and increasing the services' RPS
    technologiesUsed:
      - Java 11
      - Spring Boot
      - Apache Kafka
      - Mongo DB

  - company: "Ardecs"
    company_url: "https://www.ardecs.com/?lang=ru"
    customer: "Outstaffing"
    role: "Middle & Senior Software Engineer"
    description: "Development of a system/portal for publishing scientific papers/articles for a large foreign publisher"
    startDate: "August 2014"
    endDate: "September 2020"
    content: |
      A project to develop a system/portal for publishing scientific papers/articles for a large foreign publisher.
      The portal allowed researchers and authors to add their articles, view meta-information about them (lists of authors and co-authors,
      publication dates, current status), and invite colleagues and co-authors.

      Business processes for publication payments were implemented with different rules depending on institutions and licenses.
      Additionally, a support and manager portal was built with the ability to configure the main application

      The project had around 15-20 microservices with business logic in Java, all deployed on AWS infrastructure (EC2).
      A multinational team of 25+ people (Russia/USA/Sri Lanka), we used SAFe, and all communication was conducted in English.
    keyAchievements:
      - Development and maintenance of services (~15 services)
      - Led a small sub-team of 3 people
      - Set up CI pipelines to automate testing using Docker and Jenkins
      - Migrated legacy services to what was then a modern stack (Spring 3.x -> Spring Boot 2.2 / WebFlux)
      - Designed the architecture for part of the services together with analysts and architects
    technologiesUsed:
      - Java 8
      - Spring Boot
      - Docker
      - MySQL
      - Redis

  - company: "Ardecs"
    company_url: "https://www.ardecs.com/?lang=ru"
    role: "Junior Software Engineer"
    description: "Development of a system to automate the processes of a local printing house"
    startDate: "May 2012"
    endDate: "August 2014"
    content: |
      A small local printing house in the city of Izhevsk. We built an order intake and management portal for the company.
      The system allowed creating fairly complex orders with multiple stages and steps within each stage.
      A custom module was implemented to calculate the final order cost depending on the selected steps and materials.
    technologiesUsed:
      - Java 6/7
      - EJB
      - Activiti BPM
      - Vaadin 6
---

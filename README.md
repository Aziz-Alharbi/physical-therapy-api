# Physical therapy scheduling API

A team project for managing doctors, patients, appointments and therapy plans. I worked on doctor profiles, schedule rules, reports and booking logic. I also connected the OpenAI API to summarize patient answers.

## API map

Resource paths under `/api/v1/` include doctor, schedule, booking, patient, plan, report. See the [Java sources](./src/main/java) for HTTP methods and request models.

## Local setup

Use JDK 17+, Maven and MySQL. Create an isolated database named `capstone_project3`. Set `SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD` in your shell. Override `SPRING_DATASOURCE_URL` for a different database host. Hibernate updates the schema at startup.

From the repository root:

```sh
cd .
mvn test-compile
mvn spring-boot:run
```

Use synthetic data only. The optional AI and file scanning features send information to external services. Configure OPENAI_API_KEY and VIRUSTOTAL_API_KEY only for approved test data. File scanning stops when no key is configured.

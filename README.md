# Ofek's Cloud Server

A minimal containerized Java Spring Boot web application designed for deployment on Google Cloud Run.

## Description

This project provides a simple REST API with a single endpoint that returns a greeting message. It's built with Spring Boot and packaged in a Docker container for easy deployment to cloud platforms like Google Cloud Run.

## Technologies

- Java 21
- Spring Boot 3.2.0
- Maven
- Docker

## Prerequisites

- Docker installed on your system
- (Optional) Java 21 and Maven for local development without Docker

## Building and Running Locally

### Using Docker

1. Clone or navigate to the project directory.

2. Build the Docker image:
   ```bash
   docker build -t ofek-cloud-server .
   ```

3. Run the container:
   ```bash
   docker run -p 8080:8080 ofek-cloud-server
   ```

4. Open your browser and visit `http://localhost:8080/` to see the greeting message.

### Without Docker (Local Development)

1. Ensure Java 21 and Maven are installed.

2. Build the application:
   ```bash
   mvn clean package -DskipTests
   ```

3. Run the application:
   ```bash
   java -jar target/ofek-cloud-server-0.0.1-SNAPSHOT.jar
   ```

4. Visit `http://localhost:8080/` in your browser.

## API Endpoint

- `GET /` - Returns "Hello from Ofek's Cloud!"

## Deployment to Google Cloud Run

1. Build and tag the Docker image:
   ```bash
   docker build -t gcr.io/YOUR_PROJECT_ID/ofek-cloud-server .
   ```

2. Push to Google Container Registry:
   ```bash
   docker push gcr.io/YOUR_PROJECT_ID/ofek-cloud-server
   ```

3. Deploy to Cloud Run using the Google Cloud Console or CLI:
   ```bash
   gcloud run deploy --image gcr.io/YOUR_PROJECT_ID/ofek-cloud-server --platform managed
   ```

Replace `YOUR_PROJECT_ID` with your actual Google Cloud project ID.

## License

This project is for demonstration purposes.
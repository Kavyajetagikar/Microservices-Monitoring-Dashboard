# Microservices Monitoring Dashboard

A full-stack application built using **Java, Spring Boot, Spring Cloud, React.js, and Spring Boot Actuator** to monitor the health and availability of multiple microservices through a centralized dashboard.

## Project Overview

The Microservices Monitoring Dashboard provides a centralized interface to monitor multiple independently running Spring Boot microservices.

It uses Spring Boot Actuator to expose health endpoints for individual services and React.js to periodically retrieve and display their health status.

The application uses Netflix Eureka for service discovery and Spring Cloud Gateway for centralized API routing.

## Technologies Used

### Backend
- Java 21
- Spring Boot
- Spring Cloud
- Spring Cloud Netflix Eureka
- Spring Cloud Gateway
- Spring Boot Actuator
- Maven

### Frontend
- React.js
- JavaScript
- HTML5
- CSS3
- Axios
- Recharts

### Tools
- Spring Tool Suite (STS)
- Visual Studio Code
- Git and GitHub
- Postman
- Node.js and npm

## Architecture

The project follows a microservices architecture where each service runs independently.

```text
                 React Monitoring Dashboard
                           |
                           |
                    HTTP Requests
                           |
          +----------------+----------------+
          |                |                |
     Order Service   Payment Service    Log Service
       Port 8081       Port 8082        Port 8086
          |                |                |
          +----------------+----------------+
                           |
                    Eureka Server
                      Port 8761
                           |
                    API Gateway
                      Port 8080
```

## Microservices Components

| Component | Port | Responsibility |
|---|---:|---|
| Eureka Server | 8761 | Service registration and discovery |
| API Gateway | 8080 | Centralized API routing |
| Order Service | 8081 | Order-related operations |
| Payment Service | 8082 | Payment-related operations |
| Log Service | 8086 | Logging-related operations |
| React Dashboard | 5173 | Service health monitoring UI |

## Key Features

- **Centralized Monitoring:** Monitor multiple microservices from a single dashboard.
- **Service Discovery:** Register and discover services using Netflix Eureka.
- **API Gateway:** Route requests to backend microservices using Spring Cloud Gateway.
- **Health Monitoring:** Use Spring Boot Actuator health endpoints to check service health.
- **Automatic Health Checks:** Periodically check service availability every 10 seconds.
- **Status Indicators:** Display UP, DOWN, and UNAVAILABLE service states.
- **Responsive UI:** Display monitoring information through a React-based interface.

## How Service Monitoring Works

1. Each Spring Boot microservice exposes a health endpoint using Spring Boot Actuator.
2. The React dashboard sends HTTP GET requests to the health endpoints.
3. Spring Boot Actuator returns the health status in JSON format.
4. React processes the response and updates the dashboard.
5. If a service is unhealthy, the dashboard displays DOWN.
6. If a service cannot be reached, the dashboard displays UNAVAILABLE.
7. Health checks are automatically repeated every 10 seconds.

### Example Health Endpoint

```http
GET http://localhost:8081/actuator/health
```

Example response:

```json
{
  "status": "UP"
}
```

## Project Structure

```text
Microservices-Monitoring-Dashboard/
│
├── eureka-server/
│
├── order-service/
│
├── payment-service/
│
├── log-service/
│
├── api-gateway/
│
├── monitoring-dashboard-ui/
│   ├── public/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
├── .gitignore
└── README.md
```

## Installation and Setup

### Prerequisites

Make sure the following software is installed:

- Java Development Kit (JDK) 21
- Maven
- Node.js and npm
- Spring Tool Suite (STS)
- Visual Studio Code
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Microservices-Monitoring-Dashboard.git
```

### Step 2: Start Eureka Server

Open the Eureka Server project in STS and run the Spring Boot application.

Access the Eureka dashboard:

```text
http://localhost:8761
```

### Step 3: Start Backend Microservices

Start the following applications in STS:

1. Order Service – Port 8081
2. Payment Service – Port 8082
3. Log Service – Port 8086
4. API Gateway – Port 8080

Verify service registration in the Eureka dashboard.

### Step 4: Verify Health Endpoints

Open the following URLs in your browser:

```text
http://localhost:8081/actuator/health
http://localhost:8082/actuator/health
http://localhost:8086/actuator/health
http://localhost:8080/actuator/health
```

A healthy application should return a status of UP.

### Step 5: Start React Frontend

Navigate to the frontend directory:

```bash
cd monitoring-dashboard-ui
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the application:

```text
http://localhost:5173
```

## Monitoring Dashboard

The dashboard provides an overview of the registered services, their health status, and the last health-check time.

| Status | Description |
|---|---|
| UP | Service is healthy |
| DOWN | Service responded with an unhealthy status |
| UNAVAILABLE | Service health endpoint could not be reached |

## Future Enhancements

- Add historical service availability tracking.
- Integrate Recharts for monitoring visualizations.
- Implement centralized log aggregation.
- Add Resilience4j circuit breaker and fault-tolerance mechanisms.
- Integrate Redis caching.
- Implement real-time alerts and notifications.
- Add authentication and role-based access control.

## Learning Outcomes

Through this project, I gained practical experience in:

- Microservices architecture and distributed applications.
- Spring Boot REST API development.
- Service registration and discovery using Eureka.
- API routing using Spring Cloud Gateway.
- Application health monitoring using Spring Boot Actuator.
- React hooks and frontend-backend integration.
- Building and running multiple independent services.

👩‍💻 Developer

Kavya Jetagikar

B.E. Computer Science and Engineering

Technologies: Java | Spring Boot | React.js | MySQL | REST APIs

GitHub: https://github.com/Kavyajetagikar

⭐ If you find this project interesting, feel free to explore the repository!

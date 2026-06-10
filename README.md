# WeatherWiseNet

WeatherWiseNet is a distributed weather visualization application that allows users to view radar reflectivity plots for different regions in the United States based on a selected date and time. The application provides a web-based interface where users can log in, search for weather data, generate reflectivity plots, and access recent search history for faster repeated searches.

The project is designed using a microservices architecture. Instead of placing all backend logic inside one application, WeatherWiseNet separates responsibilities across multiple services. Each service handles a specific part of the system, such as frontend interaction, API routing, user management, radar file handling, plot generation, caching, and logging.

## Project Overview

The main purpose of WeatherWiseNet is to demonstrate how a distributed system can process and display weather radar data using multiple services written in different programming languages.

From the user side, the application flow is simple:

1. The user opens the web application.
2. The user logs in.
3. The user selects a region, date, and time.
4. The system searches for the matching radar data.
5. The backend generates a reflectivity plot.
6. The result is displayed on the frontend.
7. The user search history is stored for faster access to recent searches.

From the system side, this same request passes through several services, including a React frontend, Node.js API Gateway, backend microservices, Python weather-processing service, Java logging service, Redis cache, PostgreSQL database, MongoDB database, and Docker Compose orchestration.

## Tech Stack

### Frontend

* React.js

### Backend

* Node.js
* Python
* Java

### Databases and Cache

* PostgreSQL
* MongoDB
* Redis

### Infrastructure and Tools

* Docker
* Docker Compose
* CircleCI
* Git

## Napkin Diagram

The napkin diagram shows the high-level user flow of the application.

![Napkin Diagram](./Napkin%20Diagram.jpeg)

At a simple level, the application flow is:

```text
User -> Login -> Search Weather Data -> View Reflectivity Plot
```

The user starts from the frontend, logs into the application, enters the search parameters, and receives the generated reflectivity plot as the final result.

## Architecture Diagram

The architecture diagram shows how the frontend, API Gateway, backend services, databases, cache layer, and radar-data storage interact with each other.

![Architecture Diagram](./Architecture%20Diagram.jpeg)

## Architecture Overview

WeatherWiseNet follows a distributed microservices architecture.

The React frontend does not directly communicate with every backend service. Instead, it sends requests to the API Gateway. The API Gateway becomes the central backend entry point and decides which internal service should handle each request.

A simplified architecture flow looks like this:

```text
React UI
   |
   v
API Gateway
   |
   |-- User Management Service -> PostgreSQL
   |
   |-- Radar File Service -> Radar Data Storage
   |
   |-- Python Plot Generation Service
   |
   |-- Java User Action Logging Service -> MongoDB
   |
   |-- Redis Cache
```

## Service-by-Service Explanation

### 1. React UI

The React UI is the frontend of the application. It is the part users directly interact with in the browser.

Responsibilities of the React UI:

* Displays the login page.
* Provides the weather search form.
* Allows users to select region, date, and time.
* Sends search requests to the backend through the API Gateway.
* Displays generated reflectivity plots.
* Provides the user-facing workflow of the application.

The React UI does not directly call all backend services. It mainly communicates with the API Gateway, and the API Gateway handles the internal routing.

### 2. API Gateway

The API Gateway is the central entry point for backend communication. It is written in Node.js.

Responsibilities of the API Gateway:

* Receives requests from the React frontend.
* Routes requests to the correct backend service.
* Hides internal service details from the frontend.
* Coordinates communication between services.
* Helps manage radar search, plot generation, user history, and cached responses.
* Provides a single backend access point for the frontend.

The API Gateway is one of the most important parts of the system because it controls how requests move through the distributed architecture.

Example flow:

```text
User searches for weather reflectivity data
        |
React UI sends request
        |
API Gateway receives request
        |
API Gateway routes request to backend services
        |
Backend services process data
        |
API Gateway returns response to React UI
```

### 3. User Management Service

The User Management Service handles user-related data and login-related functionality.

Responsibilities of the User Management Service:

* Manages user information.
* Supports login-related operations.
* Stores structured user records.
* Maintains user-specific data.
* Helps retrieve user-related search history.

This service uses PostgreSQL because user data is structured and relational. For example, user ID, email, login records, and user metadata fit well into relational tables.

### 4. Radar File Service

The Radar File Service handles radar-data and radar-file-related operations.

Responsibilities of the Radar File Service:

* Receives radar search requests from the API Gateway.
* Identifies the correct radar file based on region, date, and time.
* Fetches radar file information or file references.
* Sends radar data to the processing service.
* Supports the reflectivity plot generation workflow.

This service keeps radar-file retrieval separate from the rest of the backend. That makes the system easier to maintain because radar-data lookup is handled by a dedicated service.

### 5. Python Plot Generation Service

The Python service is responsible for weather-data processing and reflectivity plot generation.

Responsibilities of the Python service:

* Receives radar data or radar-file references.
* Processes weather/radar data.
* Generates reflectivity plots.
* Returns plot output or plot metadata to the backend flow.

Python is useful for this part because weather-data processing, scientific computation, and plotting are commonly handled using Python libraries. In this system, the Python service acts as the data-processing and visualization-generation layer.

### 6. Java User Action Logging Service

The Java service handles user action logging and search event tracking.

Responsibilities of the Java service:

* Records user search activity.
* Stores user action logs.
* Tracks application usage events.
* Stores log-style records in MongoDB.
* Supports history and audit-style functionality.

MongoDB is useful for this service because user activity logs are document-style records. Different actions may contain different fields, so MongoDB gives flexibility for storing this type of data.

### 7. Redis Cache

Redis is used as the caching layer.

Responsibilities of Redis:

* Stores frequently accessed data temporarily.
* Helps retrieve recent search data faster.
* Reduces repeated backend processing.
* Improves response time for repeated searches.
* Supports faster lookup for commonly requested data.

Redis is important because users may search for the same region, date, and time multiple times. Instead of processing the same request again, the system can use cached data when available.

### 8. PostgreSQL

PostgreSQL is used for structured relational data.

Responsibilities of PostgreSQL:

* Stores user-related records.
* Maintains structured application data.
* Supports user-management queries.
* Provides relational storage for predictable data.

PostgreSQL is a good fit for data that has a clear structure and relationship between records.

### 9. MongoDB

MongoDB is used for document-style data, especially logs and activity records.

Responsibilities of MongoDB:

* Stores user action logs.
* Stores search activity records.
* Stores flexible event-based documents.
* Supports logging and history-related data.

MongoDB is useful when records do not always follow the exact same structure.

### 10. Docker Compose

Docker Compose is used to run the complete application locally.

Responsibilities of Docker Compose:

* Starts the React UI container.
* Starts backend service containers.
* Starts database and cache containers.
* Connects services through a Docker network.
* Makes local setup easier by avoiding manual service-by-service startup.

Instead of opening multiple terminals and starting each service manually, Docker Compose allows the full system to start with one main command.

## Complete Request Flow

A normal request works like this:

1. The user opens the React UI in the browser.
2. The user logs in.
3. The user selects a region, date, and time.
4. The React UI sends the request to the API Gateway.
5. The API Gateway checks whether the result is already available in Redis.
6. If the result is cached, the response can be returned faster.
7. If the result is not cached, the API Gateway forwards the request to the correct backend service.
8. The radar service finds the required radar data.
9. The Python service processes the radar data and generates the reflectivity plot.
10. The Java service logs the user action in MongoDB.
11. User-related data is stored or retrieved through the User Management Service and PostgreSQL.
12. The API Gateway sends the final response back to the React UI.
13. The React UI displays the reflectivity plot to the user.

## Why This Project Is Important

The main value of WeatherWiseNet is the distributed system architecture. The project is not only a weather visualization UI. It also demonstrates how multiple services can work together in a real microservices-based application.

This project demonstrates:

* Microservices architecture
* API Gateway pattern
* React frontend integration with backend APIs
* Multi-language backend services
* Weather/radar data processing
* Docker Compose orchestration
* Redis caching
* PostgreSQL relational storage
* MongoDB document storage
* User search-history tracking
* Service-to-service communication

## Repository Branch Structure

This repository contains the runnable Docker setup and individual services in separate branches.

| Branch                          | Purpose                                           |
| ------------------------------- | ------------------------------------------------- |
| `main`                          | Main Docker Compose setup used to run the project |
| `weatherwisenet-ui-react`       | React frontend                                    |
| `weatherwisenet-api-gateway`    | Node.js API Gateway                               |
| `weatherwisenet-node-service`   | Node.js radar/backend service                     |
| `weatherwisenet-python-service` | Python plot-generation/weather-processing service |
| `weatherwisenet-user-service`   | Node.js user-management service                   |
| `weatherwisenet-java-service`   | Java user-action logging service                  |
| `weatherwisenet-docker-comp`    | Docker Compose setup branch                       |

## Steps to Run the Project

### Prerequisites

Install the following before running the project:

* Git
* Docker Desktop
* Git Bash if using Windows

The recommended way to run this project is through Docker Compose.

### 1. Clone the Repository

```bash
git clone https://github.com/RahulUbale/weatherwisenet.git
```

### 2. Go Inside the Project Folder

```bash
cd weatherwisenet
```

### 3. Start Docker Desktop

Make sure Docker Desktop is running before executing the next command.

### 4. Build and Start the Application

```bash
docker-compose up --build -d reactui
```

### 5. Run Database Migration

For macOS and Linux:

```bash
sh migrate.sh
```

For Windows:

Open Git Bash inside the project folder and run:

```bash
sh migrate.sh
```

### 6. Open the Application

Wait a few minutes for the React UI and backend services to fully start.

Then open:

```text
http://localhost:20001
```

## Dependencies

| Dependency     | Purpose                                          |
| -------------- | ------------------------------------------------ |
| Docker         | Runs the complete containerized application      |
| MongoDB        | Stores document-style data and user action logs  |
| PostgreSQL     | Stores structured user-management data           |
| Redis          | Provides caching and faster search retrieval     |
| Conda / Py-ART | Supports radar/weather-data processing in Python |

## Manual Service Setup

The recommended setup is Docker Compose. However, each service can also be cloned and run separately from its own branch.

### React UI

```bash
git clone https://github.com/RahulUbale/weatherwisenet.git ui-react
cd ui-react
git checkout weatherwisenet-ui-react
npm install
npm start
```

### API Gateway

```bash
git clone https://github.com/RahulUbale/weatherwisenet.git weatherwisenet-api-gateway
cd weatherwisenet-api-gateway
git checkout weatherwisenet-api-gateway
npm install
npm run prod
```

### Node.js Service

```bash
git clone https://github.com/RahulUbale/weatherwisenet.git weatherwisenet-node-service
cd weatherwisenet-node-service
git checkout weatherwisenet-node-service
npm install
npm run prod
```

### Python Service

```bash
git clone https://github.com/RahulUbale/weatherwisenet.git weatherwisenet-python-service
cd weatherwisenet-python-service
git checkout weatherwisenet-python-service
pip install -r requirements.txt
python manage.py runserver
```

### User Service

```bash
git clone https://github.com/RahulUbale/weatherwisenet.git weatherwisenet-user-service
cd weatherwisenet-user-service
git checkout weatherwisenet-user-service
npm install
npm run prod
```

### Java Service

```bash
git clone https://github.com/RahulUbale/weatherwisenet.git weatherwisenet-java-service
cd weatherwisenet-java-service
git checkout weatherwisenet-java-service
```

## Future Improvements

* Add updated UI screenshots.
* Add API endpoint documentation.
* Add service-level README files.
* Add health checks for each Docker container.
* Add environment-variable documentation.
* Add automated backend tests.
* Improve logging and monitoring.
* Add CI/CD pipeline updates.

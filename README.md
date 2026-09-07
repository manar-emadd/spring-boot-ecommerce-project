# Spring E-Commerce App

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring MVC](https://img.shields.io/badge/Spring%20MVC-5.3-success)
![Hibernate](https://img.shields.io/badge/Hibernate-5.6-blue)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-Workflow-2088FF?logo=githubactions&logoColor=white)

Spring E-Commerce App is a Java web application for managing products through a server-rendered Spring MVC interface. It uses Hibernate for persistence, JSP for views, and MySQL for data storage.

![Product list](docs/images/product-list.png)

## Features

- List products
- View an individual product
- Create products
- Edit products
- Delete products
- Validate product data on the server
- Store product and product-detail data in MySQL
- Run the application and database with Docker Compose

## Technology Stack

| Area | Technology |
| --- | --- |
| Language | Java 17 |
| Web framework | Spring MVC 5.3.30 |
| Persistence | Hibernate ORM 5.6.15 |
| Views | JSP |
| UI assets | Bootstrap and project CSS |
| Database | MySQL 8.0 |
| Application server | Apache Tomcat 9 with JDK 17 |
| Build tool | Maven |
| Containers | Docker and Docker Compose |
| Image registry | Docker Hub |
| Automation | GitHub Actions |

## Architecture

The application is organized into the following layers:

- **Controller:** Maps HTTP requests under `/products`.
- **Service:** Coordinates product operations.
- **DAO:** Performs database operations through Hibernate.
- **Entity:** Represents `Product` and `ProductDetails` records.
- **View:** Renders JSP pages for lists, forms, and product details.

## Screenshots

### Product list

![Product list](docs/images/product-list.png)

### Add product

![Add product](docs/images/add-product.png)

### Product details

![Product details](docs/images/product-details.png)

## Prerequisites

- Git
- Docker Engine
- Docker Compose v2

Java 17 and Maven are also required when building outside Docker.

## Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/abdelrahmanelhabal/spring-ecommerce-app.git
cd spring-ecommerce-app
```

### 2. Resolve the Dockerfile name

The repository currently contains a lowercase file named `dockerfile`, while `docker-compose.yml` refers to `Dockerfile`. Docker filenames are case-sensitive on Linux. Rename the file before using Compose:

```bash
mv dockerfile Dockerfile
```

The GitHub Actions workflow also uses Docker's default `Dockerfile` lookup, so this rename is required for that workflow to build successfully.

### 3. Create `.env`

Create `.env` in the repository root. Do not commit this file.

```env
MYSQL_ROOT_PASSWORD=root
MYSQL_DATABASE=ProductDB

hibernate.connection.driver_class=com.mysql.cj.jdbc.Driver
hibernate.connection.url=jdbc:mysql://db:3306/ProductDB?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
hibernate.connection.username=root
hibernate.connection.password=root

hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
hibernate.show_sql=true
hibernate.hbm2ddl.auto=update
hibernate.current_session_context_class=org.springframework.orm.hibernate5.SpringSessionContext
```

These values are suitable for local development only. Use a strong password and external secret management for any shared or production environment.

### 4. Start the containers

```bash
docker compose up --build -d
```

Open the application at:

```text
http://localhost:8080/products
```

The application container listens on port `8080`. MySQL is exposed on port `3306`.

Useful commands:

```bash
# Show container status
docker compose ps

# Follow application logs
docker compose logs -f app

# Stop containers and keep database data
docker compose down

# Stop containers and remove database data
docker compose down -v
```

The `db_data` volume stores MySQL data. Removing it permanently deletes the local database contents.

## Run with Maven

To build the WAR outside Docker, install Java 17 and Maven, then run:

```bash
mvn clean verify
```

The WAR file is written to `target/spring-ecommerce-app.war`.

The application still requires a reachable MySQL database at runtime. Configure the database connection with the environment variables described above.

## Database

The schema script is located at [`database/sql_script.sql`](database/sql_script.sql). It creates the `ProductDB` database and these tables:

- `product`
- `product_details`

When using Docker Compose, MySQL creates `ProductDB` from `MYSQL_DATABASE`. Hibernate then uses `hibernate.hbm2ddl.auto=update`.

For a manually managed MySQL server, run:

```bash
mysql -u <username> -p < database/sql_script.sql
```

Update the JDBC URL, username, and password in `.env` to match that server.

## Docker Image Publishing

The workflow at [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) is manually triggered with `workflow_dispatch`. It:

1. Checks out the repository.
2. Logs in to Docker Hub.
3. Builds the application image.
4. Pushes the `latest` tag to Docker Hub.

Configure these GitHub repository secrets before running it:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`

The image name is:

```text
<DOCKERHUB_USERNAME>/spring-mvc-app:latest
```

The same operation can be performed locally after renaming the Dockerfile:

```bash
docker login
docker build -t <DOCKERHUB_USERNAME>/spring-mvc-app:latest .
docker push <DOCKERHUB_USERNAME>/spring-mvc-app:latest
```

## Project Structure

```text
.
├── .github/
│   └── workflows/
│       └── build.yml               # Manual Docker Hub image workflow
├── database/
│   └── sql_script.sql              # MySQL schema
├── docs/
│   ├── images/                     # Application screenshots
│   └── video/                      # Demonstration video files
├── src/
│   └── main/
│       ├── java/com/adminPanel/app/
│       │   ├── config/
│       │   │   ├── HibernateConfig.java
│       │   │   └── WebConfig.java
│       │   ├── controller/
│       │   │   └── ProductController.java
│       │   ├── dao/
│       │   │   ├── ProductDao.java
│       │   │   └── ProductDaoImpl.java
│       │   ├── entity/
│       │   │   ├── Product.java
│       │   │   └── ProductDetails.java
│       │   └── service/
│       │       ├── ProductService.java
│       │       └── ProductServiceImpl.java
│       └── webapp/
│           ├── resources/
│           │   ├── css/
│           │   ├── images/
│           │   └── js/
│           └── WEB-INF/
│               ├── view/
│               │   ├── product-form.jsp
│               │   ├── product-list.jsp
│               │   └── product-view.jsp
│               └── web.xml
├── .env                            # Local environment file, not committed
├── env_example                     # Root environment example
├── docker-compose.yml
├── dockerfile
├── pom.xml
└── README.md
```

## Known Limitations

- The Dockerfile is currently lowercase (`dockerfile`), but Docker Compose and the GitHub Actions workflow expect `Dockerfile` on case-sensitive systems.
- The GitHub Actions workflow is a manual image-publishing workflow. It does not deploy the application to a server.
- The local Compose configuration uses root credentials for convenience and is not a production security configuration.

## License

No license is currently specified for this project.

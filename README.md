# Spring Boot Login System

A complete authentication system built with Spring Boot 3.3.x, Spring Security 6, and H2/MySQL database support.

## 📋 Features

- User Registration with validation
- User Login with Spring Security
- Password encryption using BCrypt (strength 12)
- Protected routes
- H2 Database Console for development
- MySQL support for production
- Thymeleaf templating engine
- Modern responsive UI

## 🔧 Prerequisites

- **Java 17+** (JDK 17 or higher)
- **Maven 3.6+** or use included Maven Wrapper (`./mvnw`)
- **MySQL 8.0+** (optional, for production profile)
- **Docker & Docker Compose** (optional, for MySQL container)

## 🚀 How to Run

### Development Mode (H2 Database)

1. **Clone or navigate to the project directory:**
   ```bash
   cd demo
   ```

2. **Run the application using Maven Wrapper:**
   ```bash
   # Windows
   mvnw.cmd spring-boot:run

   # Linux/Mac
   ./mvnw spring-boot:run
   ```

3. **Or build and run the JAR:**
   ```bash
   # Windows
   mvnw.cmd clean package
   java -jar target/demo-0.0.1-SNAPSHOT.jar

   # Linux/Mac
   ./mvnw clean package
   java -jar target/demo-0.0.1-SNAPSHOT.jar
   ```

4. **Access the application:**
   - Main page: http://localhost:8080
   - Login: http://localhost:8080/login
   - Register: http://localhost:8080/register
   - H2 Console: http://localhost:8080/h2-console

### Production Mode (MySQL Database)

1. **Start MySQL using Docker Compose:**
   ```bash
   docker-compose up -d
   ```

2. **Run with production profile:**
   ```bash
   # Windows
   mvnw.cmd spring-boot:run -Dspring-boot.run.profiles=prod

   # Linux/Mac
   ./mvnw spring-boot:run -Dspring-boot.run.profiles=prod
   ```

## 📝 Application Properties Explained

### Development (`application.properties`)

```properties
# Server port - the application runs on port 8080
server.port=8080

# H2 Database - in-memory database for development
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.username=sa
spring.datasource.password=

# H2 Console - web interface to view database
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console

# Hibernate - automatically update database schema
spring.jpa.hibernate.ddl-auto=update

# Thymeleaf - disable cache for development
spring.thymeleaf.cache=false
```

### H2 Console Access

- **URL:** http://localhost:8080/h2-console
- **JDBC URL:** `jdbc:h2:mem:testdb`
- **Username:** `sa`
- **Password:** (leave empty)

## 🧪 Manual Test Script

### Test 1: Registration Flow

1. Start the application
2. Navigate to http://localhost:8080/register
3. Fill in the registration form:
   - Username: `testuser`
   - Password: `password123`
   - Confirm Password: `password123`
4. Click "Register"
5. **Expected:** Redirect to login page with success message

### Test 2: Login Flow

1. Navigate to http://localhost:8080/login
2. Enter credentials:
   - Username: `testuser` (or use default `user`)
   - Password: `password123` (or default `demo123`)
3. Click "Login"
4. **Expected:** Redirect to `/home` with welcome message

### Test 3: Protected Route Access

1. Open a new incognito/private browser window
2. Try to access http://localhost:8080/home directly
3. **Expected:** Redirect to `/login` page

### Test 4: Default User

The application creates a default user on startup:
- **Username:** `user`
- **Password:** `demo123`

### Test 5: Logout

1. While logged in, click the "Logout" button on the home page
2. **Expected:** Redirect to `/login` with logout message
3. Try to access `/home` again
4. **Expected:** Redirect to `/login`

## 🔒 Security Features

### Password Encryption
- Passwords are hashed using **BCrypt** with strength factor **12**
- Original passwords are never stored in the database
- Each password gets a unique salt

### Security Configuration
- **CSRF Protection:** Enabled for all endpoints except H2 console
- **Form-based Authentication:** Custom login page
- **Session Management:** Automatic session handling by Spring Security
- **Password Encoding:** BCrypt with 12 rounds

### Security Best Practices

1. **Never store plain-text passwords:** Always use BCrypt or stronger algorithms
2. **HTTPS in Production:** Use SSL/TLS certificates
3. **Rate Limiting:** Consider adding login attempt limits (not implemented in this demo)
4. **CSRF Protection:** Keep enabled for all production endpoints
5. **Session Security:** Use secure session cookies in production
6. **Input Validation:** Validate all user inputs (implemented with Bean Validation)
7. **SQL Injection Prevention:** Use JPA/Hibernate parameterized queries (built-in)

### Recommended Enhancements for Production

- Add account lockout after failed login attempts
- Implement password strength requirements
- Add email verification for registration
- Enable HTTPS and secure session cookies
- Add CAPTCHA to prevent bot attacks
- Implement "Remember Me" functionality
- Add password reset functionality
- Enable audit logging
- Add two-factor authentication (2FA)

## 🗄️ Switching to MySQL (Production)

### Option 1: Using Docker Compose

1. **Start MySQL container:**
   ```bash
   docker-compose up -d
   ```

2. **Update connection details in `application-prod.properties`:**
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/demo?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
   spring.datasource.username=root
   spring.datasource.password=yourpassword
   ```

3. **Run with prod profile:**
   ```bash
   ./mvnw spring-boot:run -Dspring-boot.run.profiles=prod
   ```

### Option 2: Local MySQL Installation

1. **Install MySQL 8.0+**
2. **Create database:**
   ```sql
   CREATE DATABASE demo;
   CREATE USER 'demouser'@'localhost' IDENTIFIED BY 'demopass';
   GRANT ALL PRIVILEGES ON demo.* TO 'demouser'@'localhost';
   FLUSH PRIVILEGES;
   ```

3. **Update `application-prod.properties` with your credentials**

4. **Run the application**

### MySQL Configuration Explained

```properties
# MySQL JDBC URL with parameters:
# - useSSL=false: Disable SSL for local development
# - allowPublicKeyRetrieval=true: Allow public key retrieval
# - serverTimezone=UTC: Set timezone to UTC
spring.datasource.url=jdbc:mysql://localhost:3306/demo?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC

# MySQL driver class
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# Database credentials
spring.datasource.username=root
spring.datasource.password=yourpassword

# Hibernate will update schema automatically
spring.jpa.hibernate.ddl-auto=update

# Use MySQL dialect for optimal SQL generation
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
```

## 📦 Project Structure

```
demo/
├── src/
│   ├── main/
│   │   ├── java/com/example/demo/
│   │   │   ├── config/
│   │   │   │   ├── SecurityConfig.java          # Spring Security configuration
│   │   │   │   └── DataInitializer.java         # Default user seeding
│   │   │   ├── controller/
│   │   │   │   └── AuthController.java          # Login/Register/Home endpoints
│   │   │   ├── dto/
│   │   │   │   └── RegisterRequest.java         # Registration form DTO
│   │   │   ├── model/
│   │   │   │   └── User.java                    # User entity
│   │   │   ├── repository/
│   │   │   │   └── UserRepository.java          # JPA repository
│   │   │   ├── service/
│   │   │   │   ├── AuthService.java             # Registration logic
│   │   │   │   └── UserDetailsServiceImpl.java  # Spring Security integration
│   │   │   └── DemoApplication.java             # Main application class
│   │   └── resources/
│   │       ├── static/
│   │       │   └── css/
│   │       │       └── main.css                 # Styling
│   │       ├── templates/
│   │       │   ├── login.html                   # Login page
│   │       │   ├── register.html                # Registration page
│   │       │   └── home.html                    # Protected home page
│   │       ├── application.properties            # Dev configuration (H2)
│   │       └── application-prod.properties       # Prod configuration (MySQL)
│   └── test/
│       └── java/com/example/demo/
│           └── DemoApplicationTests.java
├── pom.xml                                       # Maven dependencies
├── docker-compose.yml                            # MySQL container setup
└── README.md                                     # This file
```

## 🛠️ Technologies Used

- **Spring Boot 3.5.6** - Application framework
- **Spring Security 6** - Authentication & authorization
- **Spring Data JPA** - Data persistence
- **Hibernate** - ORM
- **H2 Database** - In-memory database (dev)
- **MySQL 8** - Relational database (prod)
- **Thymeleaf** - Server-side templating
- **Bean Validation (Hibernate Validator)** - Input validation
- **BCrypt** - Password hashing
- **Maven** - Build tool

## 📄 License

This is a demo project for educational purposes.

## 🤝 Contributing

Feel free to fork, modify, and use this project as a starting point for your own applications.

## 📞 Support

For issues or questions, please create an issue in the repository.

---

**Happy Coding! 🚀**


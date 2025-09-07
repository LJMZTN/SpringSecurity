# Spring Boot 3.2.0 Security Demo

This is a demonstration project implemented using Spring Boot 3.2.0 and Spring Security.

## Features

1. **HelloWorld API** (`GET /api/hello`)
   - Requires Spring Security authentication
   - Returns the string "Hello World"

2. **Login API** (`POST /api/login`)
   - Authenticates using username "test" and password "123456"
   - Returns login result

## Project Structure

```
src/
├── main/
│   ├── java/
│   │   └── com/
│   │       └── example/
│   │           └── demo/
│   │               ├── SpringSecurityDemoApplication.java  # Main application class
│   │               ├── config/
│   │               │   └── SecurityConfig.java            # Spring Security configuration
│   │               ├── controller/
│   │               │   ├── HelloController.java           # HelloWorld API controller
│   │               │   └── AuthController.java            # Login API controller
│   │               ├── service/
│   │               │   ├── CustomUserDetailsService.java  # User details service
│   │               │   └── AuthService.java               # Authentication service
│   │               └── dto/
│   │                   └── LoginRequest.java              # Login request DTO
│   └── resources/
│       └── application.properties                         # Application configuration
└── pom.xml                                               # Maven configuration file
```



## API Testing

### 1. Test Login API

```bash
 POST http://localhost:8080/api/login 
  -H "Content-Type: application/json" 
  -d '{"username":"test","password":"123456"}'
```

Successful response:
```json
{
  "success": true,
  "message": "Login successful",
  "username": "test"
}
```

### 2. Test HelloWorld API (Authentication Required)

```bash
 GET http://localhost:8080/api/hello 
  -u test:123456
```

Successful response:
```
Hello World
```

## User Information

- Username: `test`
- Password: `123456`
- Role: `USER`
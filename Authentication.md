### Overview
The Authentication feature provides secure user registration and login capabilities for the HopeConnect application. It implements JWT (JSON Web Token) based authentication to protect API endpoints and manage user sessions. The system handles user registration with role-based access control and validates credentials during login.

### Models

#### User
Represents a user entity in the system.
- **Attributes:**
  - `email`: Unique identifier and username (Primary Key).
  - `userName`: Full name of the user (String)
  - `email`: Unique email address used for login (String)
  - `password`: Securely hashed password (String)
  - `phoneNumber`: Contact number (String)
  - `role`: User role (Enum: Role)
  - `location`: Physical address (optional)

### Role
Enum representing user roles in the system.
- **Attributes:**
ADMIN, USER, etc. (customizable based on requirements)


## Services
### AuthenticationService
Handles core authentication business logic.
- **Methods:**
  - `register(RegisterPayload request)`: Creates new user account with encoded password and generates JWT token.
  - `authenticate(AuthenticationPayload request)`: Validates credentials and generates JWT token for valid users.


## Repositories
### UserRepository
Data access for User entity using Spring Data JPA CRUD operations.
- Includes custom method findByEmail() for authentication purposes


## Controllers
### AuthenticationController
Handles authentication-related HTTP requests.
- **Endpoints:**
  - `POST /HopeConnect/api/auth/register`: Registers a new user
  * Request Body: **RegisterPayload** (email, password, fullName, phoneNumber, role).
  * Response: **AuthenticationResponse** (JWT token)
  - `POST /HopeConnect/api/auth/authenticate`: Authenticates an existing user
  * Request Body: **AuthenticationPayload** (email, password)
  * Response: **AuthenticationResponse** (JWT token)


### UserController
Provides user information endpoints (requires authentication).
- **Endpoints:**
  - `GET /api/users/{email}/role`: Retrieves user's role
  * Response: **Role** enum.
  - `GET /api/users/{email}/location`: Retrieves user's geographic coordinates
  * Response: **Map<String, Float>** with latitude/longitude
  * Note: Uses external geocoding service to convert address

## Security Configuration
- The system uses Spring Security with:
- Password encoding (BCrypt)
- JWT token generation and validation
- Role-based authorization
- Stateless authentication

## Payloads
### RegisterPayload


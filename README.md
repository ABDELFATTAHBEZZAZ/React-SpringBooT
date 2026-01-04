# 🚀 React SpringBoot USERCRUD

A full-stack **User Management Application** built with **React** frontend and **Spring Boot** backend. This project demonstrates a complete CRUD (Create, Read, Update, Delete) system for managing users.

---

## 📌 Overview

This application provides a modern, responsive interface for managing users. The frontend is built with React and communicates with a RESTful Spring Boot API backend. Users can perform all CRUD operations through an intuitive web interface.

---

## 🔧 Tech Stack

### **Backend**
- **Java 17**
- **Spring Boot 3.2.2**
- **Spring Data JPA**
- **Spring Web**
- **Spring Validation**
- **MySQL Database**
- **Maven**

### **Frontend**
- **React 19.2.0**
- **Axios** for HTTP requests
- **React Hooks** (functional components)
- **CSS3** for styling

---

## ✨ Features

### **Backend Features**
- ✅ RESTful API endpoints
- ✅ User CRUD operations
- ✅ Data validation (Bean Validation)
- ✅ MySQL database integration
- ✅ JPA/Hibernate ORM
- ✅ CORS configuration for frontend communication
- ✅ Clean architecture (Controller, Service, Repository layers)
- ✅ Exception handling
- ✅ Auto-generated database schema

### **Frontend Features**
- ✅ List all users with real-time updates
- ✅ Create new users with form validation
- ✅ Update existing users inline
- ✅ Delete users with confirmation
- ✅ Client-side form validation
- ✅ Responsive design (mobile-friendly)
- ✅ Error handling and user feedback
- ✅ Axios for HTTP requests

---

## 📁 Project Structure

```
React-SpringBoot-USERCRUD/
├── src/                          # React Frontend
│   ├── components/
│   │   ├── UserList.js          # Component to display users
│   │   ├── UserForm.js          # Form for create/update
│   │   └── User.css             # Styles
│   ├── App.js                   # Main App component
│   └── index.js                 # Entry point
│
├── usercrud/usercrud/           # Spring Boot Backend
│   ├── src/main/java/com/example/usercrud/
│   │   ├── controller/
│   │   │   └── UserController.java    # REST endpoints
│   │   ├── service/
│   │   │   └── UserService.java       # Business logic
│   │   ├── repository/
│   │   │   └── UserRepository.java    # Data access
│   │   ├── model/
│   │   │   └── User.java              # Entity model
│   │   └── UsercrudApplication.java   # Main class
│   └── src/main/resources/
│       └── application.properties     # Configuration
│
├── package.json                 # Frontend dependencies
└── README.md                    # This file
```

---

## ▶️ Getting Started

### **Prerequisites**
- Java 17 or higher
- Node.js 14+ and npm
- MySQL 8.0+
- Maven 3.6+

### **1. Clone the Repository**
```bash
git clone https://github.com/ABDELFATTAHBEZZAZ/React-SpringBooT.git
cd React-SpringBooT
```

### **2. Database Setup**

Create a MySQL database:
```sql
CREATE DATABASE users_db;
```

Update the database configuration in `usercrud/usercrud/src/main/resources/application.properties`:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/users_db?useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
server.port=8090
```

### **3. Run the Backend**

Navigate to the Spring Boot project:
```bash
cd usercrud/usercrud
mvn spring-boot:run
```

The backend will run on: **http://localhost:8090**

### **4. Run the Frontend**

In a new terminal, navigate to the root directory:
```bash
npm install
npm start
```

The frontend will run on: **http://localhost:3000**

---

## 🌐 API Endpoints

The backend provides the following REST endpoints:

| Method | Endpoint | Description | Request Body |
|--------|----------|-------------|--------------|
| GET | `/api/users` | Get all users | - |
| GET | `/api/users/{id}` | Get user by ID | - |
| POST | `/api/users` | Create a new user | User JSON |
| PUT | `/api/users/{id}` | Update a user | User JSON |
| DELETE | `/api/users/{id}` | Delete a user | - |

**Base URL:** `http://localhost:8090/api/users`

### Example API Calls

**Get All Users:**
```bash
curl http://localhost:8090/api/users
```

**Get User by ID:**
```bash
curl http://localhost:8090/api/users/1
```

**Create User:**
```bash
curl -X POST http://localhost:8090/api/users \
  -H "Content-Type: application/json" \
  -d '{"nom":"John Doe","email":"john@example.com","age":30}'
```

**Update User:**
```bash
curl -X PUT http://localhost:8090/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"nom":"Jane Doe","email":"jane@example.com","age":25}'
```

**Delete User:**
```bash
curl -X DELETE http://localhost:8090/api/users/1
```

---

## 📝 User Model

The User entity has the following structure:

```java
{
  "id": Long,           // Auto-generated primary key
  "nom": String,        // User's name (required, not blank)
  "email": String,      // User's email (required, unique, valid email format)
  "age": Integer        // User's age (minimum 0)
}
```

### Example JSON Request/Response

**Create/Update User:**
```json
{
  "nom": "John Doe",
  "email": "john.doe@example.com",
  "age": 30
}
```

**Response:**
```json
{
  "id": 1,
  "nom": "John Doe",
  "email": "john.doe@example.com",
  "age": 30
}
```

---

## ⚙️ Configuration

### **Backend Configuration**
Edit `usercrud/usercrud/src/main/resources/application.properties`:
```properties
# Server Configuration
server.port=8090

# Database Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/users_db?useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=your_password

# JPA/Hibernate Configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

**Note:** The `ddl-auto=update` setting will automatically create/update the database schema based on your entities.

### **Frontend Configuration**
The frontend is configured to communicate with the backend at `http://localhost:8090/api/users`. Update the API base URL in the frontend code if needed.

---

## 🛠️ Development

### **Build Backend**
```bash
cd usercrud/usercrud
mvn clean package
```

The JAR file will be created in `target/usercrud-0.0.1-SNAPSHOT.jar`

### **Run Backend JAR**
```bash
java -jar target/usercrud-0.0.1-SNAPSHOT.jar
```

### **Build Frontend**
```bash
npm run build
```

This creates an optimized production build in the `build` folder.

### **Run Tests**

**Backend Tests:**
```bash
cd usercrud/usercrud
mvn test
```

**Frontend Tests:**
```bash
npm test
```

---

## 📸 Application Preview

The application provides a clean and intuitive interface for managing users:

- **User List View**: Displays all users in a table format
- **Add User Form**: Create new users with validation
- **Edit User Form**: Update existing user information
- **Delete Functionality**: Remove users with confirmation

### Features Demonstrated:
- ✅ Real-time data synchronization
- ✅ Form validation (email format, required fields)
- ✅ Responsive design
- ✅ Error handling
- ✅ Success/error notifications

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👤 Author

**ABDELFATTAH BEZZAZ**

- GitHub: [@ABDELFATTAHBEZZAZ](https://github.com/ABDELFATTAHBEZZAZ)

---

## 🙏 Acknowledgments

- Spring Boot team for the amazing framework
- React team for the powerful frontend library
- All contributors and open-source community

---

## 🐛 Troubleshooting

### Common Issues

**Backend won't start:**
- Check if MySQL is running
- Verify database credentials in `application.properties`
- Ensure port 8090 is not in use

**Frontend can't connect to backend:**
- Verify backend is running on port 8090
- Check CORS configuration in `UserController.java`
- Ensure API URL in frontend matches backend URL

**Database connection errors:**
- Verify MySQL is installed and running
- Check database name matches in `application.properties`
- Ensure user has proper permissions

## 📞 Support

If you have any questions or issues, please open an issue on the [GitHub repository](https://github.com/ABDELFATTAHBEZZAZ/React-SpringBooT/issues).

## 🔄 Future Enhancements

Potential improvements for this project:
- [ ] User authentication and authorization
- [ ] Pagination for user list
- [ ] Search and filter functionality
- [ ] User roles and permissions
- [ ] File upload for user avatars
- [ ] Email notifications
- [ ] Unit and integration tests
- [ ] Docker containerization
- [ ] CI/CD pipeline

---

**Made with ❤️ using React and Spring Boot**

⭐ If you find this project helpful, please give it a star!


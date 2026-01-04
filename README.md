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
- ✅ Data validation
- ✅ MySQL database integration
- ✅ CORS configuration for frontend communication
- ✅ Clean architecture (Controller, Service, Repository layers)

### **Frontend Features**
- ✅ List all users
- ✅ Create new users
- ✅ Update existing users
- ✅ Delete users
- ✅ Form validation
- ✅ Responsive design
- ✅ Real-time updates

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
CREATE DATABASE usercrud;
```

Update the database configuration in `usercrud/usercrud/src/main/resources/application.properties`:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/usercrud
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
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

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users` | Get all users |
| GET | `/api/users/{id}` | Get user by ID |
| POST | `/api/users` | Create a new user |
| PUT | `/api/users/{id}` | Update a user |
| DELETE | `/api/users/{id}` | Delete a user |

**Base URL:** `http://localhost:8090/api/users`

---

## 📝 User Model

```java
{
  "id": Long,
  "name": String,
  "email": String,
  "age": Integer
}
```

---

## ⚙️ Configuration

### **Backend Configuration**
Edit `usercrud/usercrud/src/main/resources/application.properties`:
```properties
server.port=8090
spring.datasource.url=jdbc:mysql://localhost:3306/usercrud
spring.datasource.username=root
spring.datasource.password=password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### **Frontend Configuration**
The frontend is configured to communicate with the backend at `http://localhost:8090/api/users`. Update the API base URL in the frontend code if needed.

---

## 🛠️ Development

### **Build Backend**
```bash
cd usercrud/usercrud
mvn clean package
```

### **Build Frontend**
```bash
npm run build
```

---

## 📸 Screenshots

*Add screenshots of your application here*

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

## 📞 Support

If you have any questions or issues, please open an issue on the [GitHub repository](https://github.com/ABDELFATTAHBEZZAZ/React-SpringBooT/issues).

---

**Made with ❤️ using React and Spring Boot**


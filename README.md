TodoRails is a full-stack web-based task management application that helps users efficiently organize and track their daily tasks. It provides a secure and user-friendly platform where users can register, log in, and manage their personal to-do lists with ease.

Features
🔐 User Registration & Login
➕ Add New Tasks
✏️ Edit Existing Tasks
✅ Mark Tasks as Completed
❌ Delete Tasks
📅 Set Priority and Due Dates
🔒 User-specific task management (data privacy)

🛠️ Tech Stack                                    
Frontend                                            Backend      
HTML5                                             Spring Boot
CSS3                                              Spring MVC
JavaScript                                        Spring Data JPA (Hibernate)
Thymeleaf (Template Engine)                       MySQL

🏗️ Architecture
This project follows the MVC (Model-View-Controller) architecture:
Controller Layer → Handles HTTP requests and responses
Service Layer → Contains business logic and validations
Repository Layer → Interacts with the database using JPA
View Layer → Built using Thymeleaf templates

🔄 Workflow
User registers and logs into the system
After login, the user is redirected to the dashboard
The dashboard displays all tasks related to the logged-in user
Users can add, update, delete, or mark tasks as completed
All actions are processed through the backend and stored in the database

⚙️ Installation & Setup
1) Clone the repository
2) Open the project in your IDE (IntelliJ / Eclipse)
3) Configure MySQL database in application.properties
4) Run the Spring Boot application
5) Open browser and go to:  http://localhost:8080

💡 Key Concepts Used
Full-stack development
MVC architecture
CRUD operations
ORM with JPA/Hibernate
Client-side & Server-side validation
Session-based authentication

👩‍💻 Author
Shashi Rekha Kake
GitHub: https://github.com/ShashiRekha-Kake

Conclusion
TodoRails demonstrates a complete full-stack application with user authentication, task management, and database integration. It is a practical implementation of real-world web development concepts using Spring Boot.



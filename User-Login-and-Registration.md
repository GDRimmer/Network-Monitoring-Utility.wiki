The user login and registration process in the Network Monitoring Utility implements a secure and straightforward approach for user management. During registration, users provide a username, email address, and password, with the system enforcing strong password requirements (minimum 10 characters, at least one uppercase letter, one number, and one special character). The application validates that the username and email are unique, and securely hashes passwords before storing them in the database. For login, users enter their username and password, with an option to remember their session for 7 days. The system authenticates the credentials by comparing the password hash, creates a session token upon successful verification, and redirects users to the main dashboard. If authentication fails, appropriate error messages are displayed. The entire process is protected against common vulnerabilities, with session management handled by Flask-Login and proper access controls implemented to restrict application features to authenticated users only.

**User Login Page**
<img width="1127" alt="login_page" src="https://github.com/user-attachments/assets/4b93a785-2a8e-429d-9576-32f4f8145194" />

**User Registration Page**
<img width="1125" alt="register_page" src="https://github.com/user-attachments/assets/23cb48fe-e883-4e94-9437-9e588d561864" />

# Users Table
Stores all platform user accounts with authentication details and role assignments.

## Key Fields:

* user_id (PK): Unique identifier for each user
* username: Unique login identifier (e.g., "john_doe2023")
* password: Encrypted password (using BCrypt)
* role: Assigned permission level (from UserRole enum)
* email: Verified contact email
* phone: Contact number
* created_at: Timestamp of account creation

# UserRole Enum
Defines permission levels for the platform:

* **ADMIN**	Full system access, user management, orphanage verification
* **DONOR**	Make donations, sponsor orphans, write reviews
* **VOLUNTEER**	Register for opportunities, update service logs
* **ORPHANAGE_MANAGER**	Manage orphanage profile, update child records, view donor reports

# AuthController API Endpoints
1. Creates new user account. 

**EndPoint :** `POST /api/auth/register`

2. Authenticates user and returns role-specific welcome message	
**EndPoint :** 	POST /api/auth/login	
**Successful Login Response: ** "Welcome donor. A login notification has been sent to your email."  

Example :   
`{`. 

`"username": "Noor Nofal",  `

    `"password": "345",  `

    `"email": "NoorNofal@example.com",  `

    `"phone": "+1234567890",    `

    `"role": "VOLUNTEER" `
`}   `

**I saved this User on My Data base **
when I login   
`{. `
`"username":"Noor Nofal","password":"345". `
`}` I will receive a notification  from admin like this 
![Notification Msg](https://drive.google.com/uc?export=view&id=1sKNuXem8jq3TxwNC78PllKTZS_pg1wEH)
# Admin Management Endpoints
1. Lists all users (Admin-only). 
		
**Endpoint:** `GET /api/auth/admin/user.  `

1. Retrieves specific user by ID. 
**Endpoint:** `GET /api/auth/admin/search_user/{userId}`	
1. Deletes user account (with confirmation email). 

**Endpoint:** `DELETE /api/auth/admin/users/{userId}`
# Security Features
1. Password Encryption:  

All passwords stored using BCrypt hashing. 

2. Role Validation:  

Registration restricts ADMIN role creation to existing admins. 

3. Session Monitoring:  
  
Login notifications sent via EmailService. 

4. Error Tracking:  

error-notification endpoint tests error reporting system. 




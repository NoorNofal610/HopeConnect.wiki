# Overview
The HopeConnect platform applies Basic Authentication to protect its REST APIs using Spring Security. This security setup ensures that only authorized users — such as Admins and Orphanage Managers — can access sensitive or restricted endpoints, while still allowing public access to select resources like authentication and review APIs.
# Users & Roles
| Username  | Password     | Role                |
| --------- | ------------ | ------------------- |
| `admin`   | `admin123`   | `ADMIN`             |
| `manager` | `manager123` | `ORPHANAGE_MANAGER` |
| `donar`   | `donar123`   | `DONOR`             |
| `volnter` | `volnter123` | `VOLUNTEER` |

** All passwords are stored securely using BCrypt encryption via BCryptPasswordEncoder.**
# Authentication Strategy
The app uses Basic HTTP Authentication:
* Every request must include a Authorization: Basic <base64 encoded credentials> header.
* The SecurityFilterChain bean configures access to endpoints based on the user’s role.
# Endpoint Access Rules
## Public Endpoints (No Login Required)
These are open to any user:
* `/api/emergency-campaigns/**`


## Admin-Only Endpoints
Accessible only to users with **ROLE_ADMIN:**
* `/api/auth/**`
* `/api/external-data/**`
* `/api/donors/**`
* `/api/sponsorships/status/**`
* `/api/reviews/**`
* `GET /api/admin/**`
* `POST /api/donations/approve`
* `/api/logistics/**`
* `/api/donations/**`
* `GET /api/errors`
* `DELETE /api/volunteer-matches/**`
* `/api/sponsorships and /api/sponsorships/**/status`  

## Orphanage Manager Endpoints
Accessible only to users with **ROLE_ORPHANAGE_MANAGER:**. 

`* /api/orphans/**`. 

`* /api/orphanages/**`.   

`* /api/volunteer-matches/**`.  

## Donor Endpoints  

Accessible only to users with **ROLE_DONOR:**.   

`* /api/donors/**`. 

`* /api/reviews/**`.  
 
`* /api/sponsorships/**`.  

## volunteer Endpoints  

Accessible only to users with **VOLUNTEER_DONOR:**.  
 
`* /api/volunteers/**`.  
 
`* /api/volunteer-matches/**`. 

 
 
# Notes & Best Practices
* Use Postman or curl to test endpoints with Basic Auth.
* In future versions, consider switching to JWT for stateless token-based security.
* Store users in a database instead of in-memory for real-world deployment.



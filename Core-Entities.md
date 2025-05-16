# Orphans & Orphanages
HopeConnect’s Orphans & Orphanages module is the heart of the platform, ensuring that orphaned children in Gaza receive proper care, support, and sponsorship while maintaining transparency for donors and volunteers.
## 1. Orphans Table
Stores detailed profiles of orphaned children to facilitate sponsorships, medical aid, and educational support.
### Key Fields:
* orphan_id (PK): Unique identifier for each child.
* name: Full name of the orphan.
* age: Current age of the child.
* gender: Gender (Male/Female/Other).
* education_status: Current schooling status (e.g., "Enrolled," "Dropped Out").
* health_condition: Medical history or special needs.
* orphanage_id (FK): Links the child to their residing orphanage.
### Functionality:
* Sponsorship Tracking: Donors can sponsor individual children, with updates on their well-being.
* Education & Health Monitoring: Tracks school progress and medical needs.
* Real-Time Updates: Donors receive reports, photos, and progress updates.
### Orphan API Documentation
This API provides endpoints to manage orphan profiles, including CRUD operations, filtering, and photo uploads. Built with Spring Boot, it ensures secure and efficient handling of orphan data for the HopeConnect platform
* Base URL
https://api.hopeconnect.org/api/orphans

* Endpoints
1.Get All Orphans. 

**Endpoint:** `GET /api/orphans. `

**Description:** Retrieves a list of all orphans with their details.  

2. Get Orphan by ID.  

**Endpoint:** `GET /api/orphans/{id}.` 

**Description:** Fetches details of a specific orphan. 

3.  Create a New Orphan.  

**Endpoint:**` POST /api/orphans. `

**Description:** Adds a new orphan to the database.  
4.  Update Orphan Details  

**Endpoint:** `PUT /api/orphans/update/{id}. `

**Description:** Modifies an existing orphan's record.  
5. Delete an Orphan. 

**Endpoint: **`DELETE /api/orphans/delete/{id}. `

**Description:** Removes an orphan from the system.  
6. Get Orphans by Orphanage. 
**Endpoint:** GET /api/orphans/by-orphanage/{orphanageId}. 

**Description:** Lists all orphans in a specific orphanage.  

7. Get Orphans by Age Range. 

**Endpoint:** `GET /api/orphans/by-age?minAge=5&maxAge=12. `

**Description: **Filters orphans between two ages.  

 
8. Get Orphans by Education Status  

**Endpoint:** `GET /api/orphans/by-education?educationStatus=Enrolled. `

**Description: **Filters orphans by school enrollment status.

9. Get Orphans by Gender. 

**Endpoint:** `GET /api/orphans/by-gender/{gender}. `

**Description:** Filters by MALE, FEMALE, or OTHER.  
10. Upload Orphan Photo. 

**Endpoint:** `POST /api/orphans/{id}/upload-photo.` 

**Description:** Uploads a profile picture for an orphan.  
11. Get Orphan Photo    

**Endpoint:** `GET /api/orphans/photo/{filename}. `

**Description:** Retrieves an uploaded photo.
### Security & Validation
* Role-Based Access: Only admins/orphanage managers can modify records.  
`  .requestMatchers("/api/orphans/**", "/api/orphanages/**").hasRole("ORPHANAGE_MANAGER")`

* Input Validation: Age must be positive, name not blank.
* File Uploads: Restricted to images (<5MB).  

## Orphanages Table
Stores comprehensive information about orphanage facilities to ensure transparency, verification, and efficient management of child welfare services.
### Key Fields:
* orphanage_id (PK): Unique identifier for each orphanage facility.
* name: Official name of the orphanage (e.g., "Al-Amal Children's Home").
* location: Physical address of the orphanage (city/district level for security).
* contact_info: Official contact details (email/phone) for inquiries.
* verified_status: Boolean flag indicating verification status (true = vetted by HopeConnect).
* rating: Average rating (0-5 stars) based on donor reviews.
### Business Rules:
1. Verification System:  

Only orphanages with verified_status=true can receive sponsorships. 

Requires admin approval after document verification. 

2. Rating Automation:  

Updated automatically when new reviews are submitted. 

Visible to donors when selecting orphanages to support. 

3. Data Integrity:  

Orphanage deletion cascades to all associated orphans (configurable). 

Location data will integrate with mapping APIs in future versions. 


## Orphanage API Documentation
This API manages orphanage records for HopeConnect, including CRUD operations, verification status, and location-based filtering. Built with Spring Boot, it ensures secure and transparent handling of orphanage data.
### Base URL
https://api.hopeconnect.org/api/orphanages

### Endpoints
1. Get All Orphanages. 

**Endpoint:** `GET /api/orphanages.  `

**Description:** Retrieves a list of all orphanages.  
2. Get Orphanage by ID. 

**Endpoint:** `GET /api/orphanages/{id}. `

**Description:** Fetches details of a specific orphanage.
3. Create a New Orphanage  

**Endpoint:** POST /api/orphanages. 

**Description:** Registers a new orphanage. 
4. Update Orphanage Details. 

**Endpoint:** `PUT /api/orphanages/update/{id}`. 

**Description:** Modifies an orphanage's record (e.g., verification status). 


5. Delete an Orphanage. 

**Endpoint:**` DELETE /api/orphanages/delete/{id}. `

**Description: **Removes an orphanage (admins only).
6. Get Orphanages by Name. 

**Endpoint:** `GET /api/orphanages/by-name/{name}. `

**Description:** Searches orphanages by name (case-insensitive).  

7. Get Orphanages by Location. 

**Endpoint:** `GET /api/orphanages/by-location/{location}. `

**Description:** Filters orphanages by city/region.  

8. Get Orphanages by Verification Status

**Endpoint:** `GET /api/orphanages/by-verified/{status}`
**Description:** Lists verified (true) or unverified (false) orphanages.

### Security & Validation

**Role-Based Access:**
* Only admins can verify/delete orphanages.
* Orphanage managers can update their own records.
**Input Checks:**
location and contactInfo must be non-empty.
rating auto-calculated from donor reviews.
  




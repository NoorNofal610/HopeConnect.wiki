# Volunteers 
Stores information about individuals offering their time and skills.
## Attributes

* **volunteer_id (PK)**: Unique identifier for each volunteer.
* **name**: Full name of the volunteer.
* **email**: Contact email address of the volunteer.
* **phone**: Contact phone number of the volunteer.
* **skills**: List of skills the volunteer possesses.
* **availability**: Availability for volunteering (e.g., weekdays, weekends).
* **preferences**: Specific interests or preferred tasks (e.g., teaching, event management).

## Methods (VolunteerService)
* **getAllVolunteers()** - Retrieves all volunteers from the database.
* **getVolunteerById(Long id)** - Finds a volunteer by their ID.
* **getVolunteersByName(String name**) - Searches for volunteers by name (case-insensitive).
* **getVolunteersBySkills(List skills)** - Searches for volunteers with specific skills.
* **saveVolunteer(Volunteer volunteer)** - Store new volunteer information in the database.
* **deleteVolunteer(Long id)** - Deletes a volunteer by their ID.
* **existsById(Long id)** - Checks if a volunteer exists by ID.
*** updateVolunteer(Long id, Volunteer volunteerDetails)** - Updates a volunteer’s non-null fields by ID.

## VolunteerController
This class handles all HTTP requests related to Volunteers and acts as a bridge between the frontend and the VolunteerService. It uses the @RestController annotation to expose endpoints for creating, reading, updating, and deleting volunteer data.

### Volunteer Endpoints
**1.Get All Volunteers**  

**Endpoint**: `GET /api/volunteers`  

**Description**: Returns a list of all volunteers.

**2.Get Volunteer by ID**  

**Endpoint**: `GET /api/volunteers/{id}`  

**Description**: Returns a single volunteer by ID.

**3.Search Volunteers by Name**  

**Endpoint**: `GET /api/volunteers/by-name/{name}`  

**Description**: Searches for volunteers by name (case-insensitive).

**4.Search Volunteers by Skills**  

**Endpoint**: `GET /api/volunteers/by-skills`  

**Description**: Searches for volunteers with specific skills.

**5.Create Volunteer**  

**Endpoint**: `POST /api/volunteers`  

**Description**: Creates a new volunteer.

**6.Delete Volunteer by ID**  

**Endpoint**: `DELETE /api/volunteers/delete/{id}`  

**Description**: Deletes a volunteer by ID, with error handling.

**7.Update Volunteer by ID**  

**Endpoint**: `PUT /api/volunteers/update/{id}`  

**Description**: Updates a volunteer’s information by ID, with error handling.


# Volunteer Matches
Tracks volunteer opportunities and assignments to orphanages.

## Attributes
* **match_id (PK)**: Unique identifier for each volunteer match.
* **volunteer_id (FK)**: The ID of the volunteer involved in the match.
* **orphanage_id (FK)**: The ID of the orphanage involved in the match.
* **service_type**: The type of service provided by the volunteer (e.g., teaching, medical assistance).
* **date**: The date of the volunteer match.
* **status**: The current status of the match (e.g., Pending, Active, Completed, Cancelled).

## Methods (VolunteerMatchService)
* **createMatch(VolunteerMatchDTO request)** - Creates a new volunteer match with a volunteer and orphanage.
* **getAllMatches()** - Retrieves all volunteer matches.
* **getMatchesByVolunteer(Long volunteerId)** - Returns all matches for a specific volunteer.
* **getMatchesByOrphanage(Long orphanageId)** - Returns all matches for a specific orphanage.
* **updateStatus(Long matchId, String newStatus)** - Updates the status of a volunteer match.
* **deleteMatch(Long matchId)** - Deletes a volunteer match by ID, with error handling.

### VolunteerMatchController
This class handles all HTTP requests related to Volunteer Matches and acts as a bridge between the frontend and the VolunteerMatchService. It uses the @RestController annotation to expose endpoints for creating, reading, updating, and deleting volunteer match data.

### Volunteer Match Endpoints
**1.Create Volunteer Match**  

**Endpoint**: `POST /api/volunteer-matches`  

**Description**: Creates a new volunteer match.

**2.Get All Volunteer Matches**  

**Endpoint**: `GET /api/volunteer-matches`  

**Description**: Returns a list of all volunteer matches.

**3.Get Volunteer Matches by Volunteer ID**  

**Endpoint**: `GET /api/volunteer-matches/volunteer/{volunteerId}`  

**Description**: Returns all matches for a specific volunteer.

**4.Get Volunteer Matches by Orphanage ID**  

**Endpoint**: `GET /api/volunteer-matches/orphanage/{orphanageId}`  

**Description**: Returns all matches for a specific orphanage.

**5.Update Volunteer Match Status**  

**Endpoint**: `PATCH /api/volunteer-matches/{matchId}/status`  

**Description**: Updates the status of a volunteer match.

**6.Delete Volunteer Match**  

**Endpoint**: `DELETE /api/volunteer-matches/{matchId}`  

**Description**: Deletes a volunteer match by ID, with error handling.  


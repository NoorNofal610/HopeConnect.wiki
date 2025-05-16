# Volunteers 
Stores information about individuals offering their time and skills.

## Attributes (Volunteer Entity)
* **volunteer_id (PK) **- Unique identifier for each volunteer.

* **name **- Name of the volunteer.

* **email **- Contact email address of the volunteer.

* **phone **- Contact number of the volunteer.

* **skills **- Skills that the volunteer possesses.

* **availability **- Availability status of the volunteer.

* **preferences **- Preferences regarding volunteer work.

## Methods (VolunteerService)
* **createVolunteer(Volunteer volunteer) **- Creates a new volunteer.

* **getAllVolunteers()** - Fetches all volunteers.

* **getVolunteerById(Long id)** - Fetches a single volunteer by ID.

* **getVolunteersBySkill(String skill)** - Searches for volunteers by skill.

* **getVolunteersByAvailability(String availability)** - Searches for volunteers by availability.

* **updateVolunteer(Long id, Volunteer volunteerDetails)** - Updates a volunteer's information by ID.

* **deleteVolunteer(Long id)** - Deletes a volunteer by ID.


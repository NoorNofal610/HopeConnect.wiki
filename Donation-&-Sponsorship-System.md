# Donors 
Information about individuals or organizations making donations.
## Attributes
* **donor_id (PK)**: Unique identifier for each donor.
* **name**: Full name of the donor.
* **email**: Contact email address of the donor.
* **phone**: Contact phone number of the donor.
* **address**: Physical address of the donor.
* **donation_history**: Record of past donations made by the donor.
* **preferences**: Specific interests or preferences for donations (e.g., only educational support).

## Methods (DonorService)
* **getAllDonors()** - Retrieves all donors from the database.
* **getDonorById(Long id)** - Finds a donor by their ID.
* **getDonorsByName(String name)** - Searches for donors by name (case-insensitive).
* **getDonorsByAddress(String address)**- Searches for donors by address (case-insensitive).
* ****convertToDTO(Donor donor)**** - Converts a Donor entity to a DonorDTO.
* **saveDonor(Donor donor)** - Store new donor information in the database.
* **deleteDonor(Long id)** - Deletes a donor by their ID.
* **existsById(Long id)** - Checks if a donor exists by ID.
* **updateDonor(Long id, Donor donorDetails)** - Updates a donor’s non-null fields by ID.

## DonorController
This class handles all HTTP requests related to Donors and acts as a bridge between the frontend and the DonorService. It uses the @RestController annotation to expose endpoints for creating, reading, updating, and deleting donor data.
### Donor Endpoints
**1.Get All Donors**  

**Endpoint**: `GET /api/donors`  

**Description**: Returns a list of all donors.

**2.Get Donor by ID  **

**Endpoint**: `GET /api/donors/{id} ` 

**Description**: Returns a single donor by ID.

**3.Search Donors by Name  **

**Endpoint**: `GET /api/donors/by-name/{name} ` 

**Description**: Searches for donors by name (case-insensitive).

**4.Search Donors by Address  **

**Endpoint**: `GET /api/donors/by-address/{address}`  

**Description**: Searches for donors by address (case-insensitive).

**5.Create Donor  **

**Endpoint**: `POST /api/donors`  

**Description**: Creates a new donor.

**6.Delete Donor by ID  **

**Endpoint**: `DELETE /api/donors/delete/{id`}  

**Description**: Deletes a donor by ID, with error handling.

**7.Update Donor by ID  **

**Endpoint**: `PUT /api/donors/update/{id}`  

**Description**: Updates a donor’s information by ID, with error handling.

# Donations
Tracks all monetary and physical donations made through the platform.
## Attributes
* **donation_id (PK)**: Unique identifier for each donation.
* **donor_id (FK)**: Reference to the donor who made the donation.
* **orphanage_id (FK)**: Reference to the orphanage receiving the donation.
* **amount**: Monetary value of the donation.
* **category**: Type of donation (e.g., food, education, medical).
* **date**: Date the donation was made.
* **status**: Current status of the donation (e.g., pending, completed, canceled).

## Methods (DonationService)
* **createDonation(DonationDTO donationDTO)** - Creates a new donation entry in the database.
* **getAllDonations()** - Retrieves all donations from the database.
* **getDonationById(Long id)** - Finds a specific donation by its ID.
* **getDonationsByDonorId(Long donorId)** - Finds all donations made by a specific donor.
* **getDonationsByOrphanageId(Long orphanageId)** - Finds all donations received by a specific orphanage.
* **getDonationsByCategory(String category)** - Finds all donations in a specific category.
* **getDonationsByStatus(String status)** - Finds all donations with a specific status.
* **getDonationsByAmountRange(Double minAmount, Double maxAmount)** - Finds donations within a specific amount range.
* **getDonationsByDateRange(LocalDate startDate, LocalDate endDate) **- Finds donations within a specific date range.
* **updateDonation(Long id, DonationDTO donationDTO)** - Updates an existing donation’s non-null fields by ID.
* **existsById(Long id)** - Checks if a donation exists by ID.
* **deleteDonation(Long id)** - Deletes a donation by its ID.
* **convertToDTO(Donation donation)** - Converts a Donation entity to a DonationDTO object.

## DonationController
This class handles all HTTP requests related to Donations and acts as a bridge between the frontend and the DonationService. It uses the @RestController annotation to expose endpoints for creating, reading, updating, and deleting donation data.
### Donation Endpoints
**1.Create Donation  **

**Endpoint**: `POST /api/donations ` 

**Description**: Creates a new donation.

**2.Get All Donations  **

**Endpoint**: `GET /api/donations`  

**Description**: Returns a list of all donations.

**3.Get Donation by ID  **

**Endpoint**: `GET /api/donations/{id}`  

**Description**: Returns a single donation by ID.

**4.Get Donations by Donor ID  **

**Endpoint**: `GET /api/donations/donor-id/{donorId}`  

**Description**: Returns donations by donor ID.

**5.Get Donations by Orphanage ID  **

**Endpoint**: `GET /api/donations/orphanage-id/{orphanageId}`  

**Description**: Returns donations by orphanage ID.

**6.Get Donations by Category  **

**Endpoint**: `GET /api/donations/category/{category} ` 

**Description**: Returns donations by category.

**7.Get Donations by Status  **

**Endpoint**: `GET /api/donations/status/{status}`  

**Description**: Returns donations by status.

**8.Get Donations by Amount Range  **

**Endpoint**: `GET /api/donations/amount`  

**Description**: Returns donations within a specified amount range.

**9.Get Donations by Date Range  **

**Endpoint**: `GET /api/donations/date-range`  

**Description**: Returns donations within a specified date range.

**10.Update Donation  **

**Endpoint**: `PUT /api/donations/update/{id} ` 

**Description**: Updates a donation’s information by ID.

**11.Delete Donation  **

**Endpoint**: `DELETE /api/donations/delete/{id} ` 

**Description**: Deletes a donation by ID, with error handling.



# Sponsorships
Manages direct child sponsorship programs linking donors to specific orphans.

## SponsorshipStatus Enum
> * **ACTIVE**- The sponsorship is currently active and ongoing.
> * **COMPLETED**- The sponsorship has successfully reached its end date.
> * **CANCELLED**- The sponsorship was terminated before completion.
> * **PENDING**- The sponsorship is awaiting approval or activation.
> * **SUSPENDED**- The sponsorship is temporarily paused.

## Attributes
* **sponsorship_id (PK)**: Unique identifier for each sponsorship.
* **donor_id (FK)**: Reference to the donor providing the sponsorship.
* **orphan_id (FK)**: Reference to the orphan receiving the sponsorship.
* **start_date**: Date the sponsorship began.
* **end_date**: Date the sponsorship is set to end (if applicable).
* **monthly_amount**: Monthly financial contribution amount.
* **notes**: Any additional information about the sponsorship.
* **status**: Current status of the sponsorship (e.g., active, completed, canceled).

## Methods (SponsorshipService)
* **createSponsorship(Long donorId, Long orphanId, LocalDate startDate, LocalDate endDate, Double monthlyAmount, String notes)** - Creates a new sponsorship.
*** getSponsorshipsByDonor(Long donorId) **- Finds all sponsorships associated with a specific donor.
* **getSponsorshipsByOrphan(Long orphanId)** - Finds all sponsorships associated with a specific orphan.
* **getActiveSponsorships()** - Retrieves all active sponsorships.
* **getSponsorshipsBetweenDates(LocalDate start, LocalDate end)** - Finds sponsorships that started within a specific date range.
* **updateSponsorshipStatus(Long sponsorshipId, SponsorshipStatus status)** - Updates the status of a sponsorship.
* **deleteSponsorship(Long sponsorshipId)** - Deletes a sponsorship by its ID.

## SponsorshipController
This class handles all HTTP requests related to Sponsorships and acts as a bridge between the frontend and the SponsorshipService. It uses the @RestController annotation to expose endpoints for creating, reading, updating, and deleting sponsorship data.

### Sponsorship Endpoints
**1.Create Sponsorship  **

**Endpoint**: `POST /api/sponsorships`  

**Description**: Creates a new sponsorship.

**2.Get Sponsorships by Donor ID  **

**Endpoint**: `GET /api/sponsorships/donor/{donorId} ` 

**Description**: Returns all sponsorships for a specific donor.

**3.Get Sponsorships by Orphan ID  **

**Endpoint**: `GET /api/sponsorships/orphan/{orphanId}`  

**Description**: Returns all sponsorships for a specific orphan.

**4.Get Active Sponsorships  **

**Endpoint**: `GET /api/sponsorships/active`  

**Description**: Returns all active sponsorships.

**5.Update Sponsorship Status  **

**Endpoint**: `PATCH /api/sponsorships/{sponsorshipId}/status ` 

**Description**: Updates the status of a sponsorship.

**6.Get Sponsorships Between Dates  **

**Endpoint**: `GET /api/sponsorships/between-dates`  

**Description**: Returns sponsorships within a specific date range.

**7.Delete Sponsorship  **

**Endpoint**: `DELETE /api/sponsorships/{sponsorshipId}`  

**Description**: Deletes a sponsorship by ID, with error handling.


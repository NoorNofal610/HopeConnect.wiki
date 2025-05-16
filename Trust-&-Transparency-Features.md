# Reviews
Allows donors to rate and review orphanages they've supported.

## Attributes
* **review_id (PK)**: Unique identifier for each review.
* **donor_id (FK)**: The ID of the donor who created the review.
* **orphanage_id (FK)**: The ID of the orphanage being reviewed.
* **rating**: The numerical rating provided by the donor (typically 1-5).
* **comment**: The text feedback provided by the donor.
* **date**: The date the review was created.
* **status**: The current status of the review (e.g., Active, Pending, Removed).

## Methods (ReviewService)
* **createReview(Long donorId, Long orphanageId, Integer rating, String comment)** - Creates a new review for an orphanage by a donor.
* **getReviewsByDonor(Long donorId)** - Retrieves all reviews created by a specific donor.
* **getReviewsByOrphanage(Long orphanageId)** - Retrieves all reviews for a specific orphanage.
* **getReviewsByOrphanageAndRating(Long orphanageId, Integer rating)** - Retrieves reviews for a specific orphanage with a specific rating.
* **getActiveReviews()** - Returns all reviews with the status "Active".
* **getAverageRatingByOrphanageId(Long orphanageId)** - Calculates the average rating for a specific orphanage.
* **updateReviewStatus(Long reviewId, ReviewStatus status)** - Updates the status of a review.
* **getReviewsBetweenDates(LocalDate start, LocalDate end)** - Retrieves reviews created within a specific date range.
* **getReviewsByMinRating(Integer minRating)** - Retrieves reviews with a rating greater than or equal to a specified minimum.
* **deleteReview(Long reviewId)** - Deletes a review by ID, with error handling.

## ReviewController
This class handles all HTTP requests related to Reviews and acts as a bridge between the frontend and the ReviewService. It uses the @RestController annotation to expose endpoints for creating, reading, updating, and deleting review data.

### Review Endpoints
1.**Create Review**  

**Endpoint**:` POST /api/reviews`  

**Description**: Creates a new review.

**2.Get Reviews by Donor ID**  

**Endpoint**: `GET /api/reviews/donor/{donorId}`  

**Description**: Returns all reviews for a specific donor.

**3.Get Reviews by Orphanage ID**  

**Endpoint**: `GET /api/reviews/orphanage/{orphanageId}`  

**Description**: Returns all reviews for a specific orphanage.

**4.Get Average Rating for Orphanage**  

**Endpoint**: `GET /api/reviews/orphanage/{orphanageId}/average`  

**Description**: Returns the average rating for a specific orphanage.

**5.Get Reviews by Orphanage and Rating**  

**Endpoint**: `GET /api/reviews/orphanage/{orphanageId}/rating/{rating}`  

**Description**: Returns all reviews for a specific orphanage with a specific rating.

**6.Get Active Reviews**  

**Endpoint**: `GET /api/reviews/active`  

**Description**: Returns all active reviews.

**7.Update Review Status**  

**Endpoint**: `PATCH /api/reviews/{reviewId}/status`  

**Description**: Updates the status of a review.

**8.Get Reviews Between Dates**  

**Endpoint**: `GET /api/reviews/between-dates`  

**Description**: Returns reviews created within a specified date range.

**9.Get Reviews with Minimum Rating**  

**Endpoint**: `GET /api/reviews/rating/{minRating}`  

**Description**: Returns reviews with a rating greater than or equal to a specified minimum.

**10.Delete Review**  

**Endpoint**: `DELETE /api/reviews/{reviewId}`  

**Description**: Deletes a review by ID, with error handling.

# Logistics
Manages the physical delivery process for tangible donations.

## Attributes
* **logistics_id (PK)**: Unique identifier for each logistics record.
* **donation_id (FK)**: The ID of the related donation.
* **pickup_location**: The location where the donation will be picked up.
* **delivery_location**: The location where the donation will be delivered.
* **status**: The current status of the logistics (e.g., Pending, In Transit, Delivered).

## Methods (LogisticsService)
* **createLogistics(LogisticsDTO logisticsDTO)** - Creates a new logistics record linked to a donation.
* **getAllLogistics()** - Retrieves all logistics records.
* **getLogisticsById(Long id)** - Retrieves a logistics record by its ID.
* **updateLogistics(Long id, LogisticsDTO logisticsDTO)** - Updates an existing logistics record by ID.
* **deleteLogistics(Long id)** - Deletes a logistics record by ID with error handling.
* **existsById(Long id)** - Checks if a logistics record exists by ID.
* **getLogisticsByDonationId(Long donationId)** - Retrieves logistics records associated with a specific donation.
* **getLogisticsByStatus(String status)** - Retrieves logistics records filtered by status.
* **getLogisticsByPickupLocation(String location)** - Retrieves logistics records filtered by pickup location (supports partial match).
* **getLogisticsByDeliveryLocation(String location)** - Retrieves logistics records filtered by delivery location (supports partial match).

## LogisticsController
This class handles all HTTP requests related to Logistics and acts as a bridge between the frontend and the LogisticsService. It uses the @RestController annotation to expose endpoints for creating, reading, updating, and deleting logistics records that track the transportation details of physical donations.

### Logistics Endpoints
**1.Create Logistics Record**  

**Endpoint**: `POST /api/logistics`  

**Description**: Creates a new logistics record for a donation, including pickup location, delivery location, and status.

**2.Get All Logistics Records**  

**Endpoint**: `GET /api/logistics`  

**Description**: Retrieves a list of all logistics records.

**3.Get Logistics by ID**  

**Endpoint**: `GET /api/logistics/{id}`  

**Description**: Retrieves a logistics record by its unique logistics ID.

**4.Get Logistics by Donation ID**  

**Endpoint**: `GET /api/logistics/donation/{donationId}`  

**Description**: Retrieves all logistics records associated with a specific donation ID.

**5.Get Logistics by Status**  

**Endpoint**: `GET /api/logistics/status/{status}`  

**Description**: Retrieves all logistics records filtered by their status (e.g., pending, completed).

**6.Get Logistics by Pickup Location**  

**Endpoint**: `GET /api/logistics/pickup-location?location={location}`  

**Description**: Retrieves logistics records where the pickup location contains the specified location string.

**7.Get Logistics by Delivery Location**  

**Endpoint**: `GET /api/logistics/delivery-location?location={location}`  

**Description**: Retrieves logistics records where the delivery location contains the specified location string.

**8.Update Logistics Record**  

**Endpoint**: `PUT /api/logistics/{id}`  

**Description**: Updates the logistics record with the given ID. Allows changing donation reference, pickup/delivery locations, and status.

**9.Delete Logistics Record**  

**Endpoint**: `DELETE /api/logistics/{id}`  

**Description**: Deletes the logistics record with the specified ID.


# Error Logging System
Tracks and categorizes system exceptions for monitoring and debugging.

# Error_Logs Table Structure
## Key Fields
* `log_id (Primary Key):` Unique error identifier (Long)
* `timestamp:` Date and time when the error occurred (auto-recorded) (DateTime)
* `error_message:` Full exception or error details (Text)
* `severity:` Severity level of the error (Enum: LOW, MEDIUM, HIGH, CRITICAL)
* `user_id (Foreign Key):` Associated user if logged in (Long)
* `class:` Java class where the error originated (String)
* `method:` Method where the error occurred (String)
## Key Features. 

### **Automated Capture:** Global exception handler logs all errors. 

### **Severity Classification:**  


`@ExceptionHandler`. 

`public ResponseEntity<Object> handleAllExceptions(Exception ex) {`. 

    `errorLogService.logError(ex, ErrorSeverity.HIGH, ...);`. 

`}`. 

### API Endpoints:
GET /api/errors - Retrieves last 10 errors
GET /api/errors?severity=HIGH - Filters by severity

## Sample Error Record. 

`{`.   

  `"timestamp": "2023-11-20T14:32:45",`. 

  `"error_message": "NullPointerException in DonationService",`. 

  `"severity": "HIGH",`. 

  `"user_id": 1023,`. 

  `"class": "com.example.DonationService",`. 

  `"method": "processPayment"`. 

`}`. 
# External API Integration
Manages data from third-party services like weather, news, and mapping APIs.

## Key Fields : 
* `data_id (Primary Key):` Unique data identifier (Long)
* `api_name:` Name of the source API (e.g., "WeatherAPI") (String)
* `data: Raw` API response in JSON format (JSON)
* `timestamp:` Date and time when the data was fetched (DateTime)
## Key Components
### Service Layer:
`public ExternalDataDTO fetchExternalData() {. 

    ExternalData data = restTemplate.getForObject(API_URL, ExternalData.class);  

    repository.save(data); // Persists to database. 

    return mapToDTO(data);  

}`. 

### Data Flow
1. Scheduled job fetches external data
2. Results stored with timestamp
3. Available via:
`GET /api/external-data. 

GET /api/external-data/{id}`. 
## System Architecture
![](https://drive.google.com/uc?export=download&id=1nJo8LPLRQLX9eDJC2mD2v2F19Eh0gHZq)


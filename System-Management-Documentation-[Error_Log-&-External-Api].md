# Error Logging System
In large-scale systems like HopeConnect, error handling is not just about showing meaningful messages — it's also about tracking, diagnosing, and improving the system over time. Our Error Logging System captures and categorizes errors across the application to support maintainability, security, and transparency.
# Why Use Error Logging?
* Monitor critical failures in production.  

* Track user issues like unauthorized access or resource not found.   

* Facilitate debugging by providing contextual data (request info, class/method, timestamp).   

* Support auditing and analytics by storing logs with severity levels.  
# Architecture
*  A central GlobalExceptionHandler annotated with @RestControllerAdvice.   

*  Custom exceptions like UserNotFoundException, UnauthorizedAccessException, etc.   

*  An ErrorLogService that handles persistence and processing of log records.  

*  An enum ErrorSeverity to classify logs as LOW, MEDIUM, or HIGH.  
# How It Works
## 1. Exception Thrown
Controllers or services throw custom exceptions like:

`throw new UserNotFoundException("User not found with ID " + id);
`
## 2. Exception Caught
The GlobalExceptionHandler catches and logs the error:   

`@ExceptionHandler(UserNotFoundException.class)
public ResponseEntity<String> handleUserNotFound(UserNotFoundException ex, HttpServletRequest request) {
    errorLogService.logError(ex, ErrorSeverity.LOW, this.getClass(), "handleUserNotFound", request);
    return new ResponseEntity<>(ex.getMessage(), HttpStatus.NOT_FOUND);
}
`
## 3. Error Logged
The ErrorLogService could store the error in a database or file:

`public void logError(Exception ex, ErrorSeverity severity, Class<?> sourceClass, String method, HttpServletRequest request) {
    // Save log to DB or file with timestamp, IP, URL, class/method, and severity
}
`
# ✨ Benefits
* **Clean Controllers:** Business logic isn't cluttered with error handling.
* **Consistency:** All error responses follow a standard format.
* **Maintainability:** Easily track and categorize application failures.
* **Security:** Critical events like unauthorized access are highlighted.

 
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


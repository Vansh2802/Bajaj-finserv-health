# BajajFinservTest2

A Spring Boot application designed to interact with the BajajFinserv hiring API. This application generates a webhook, obtains an access token, and submits a SQL query solution.

## Overview

This is a command-line Spring Boot application that:
1. Calls the **Generate Webhook API** to obtain webhook URL and access token
2. Constructs a SQL query to retrieve specific employee payment information
3. Submits the query result to the provided webhook endpoint

## Features

- **API Integration**: Connects to BajajFinserv hiring API endpoint
- **Webhook Generation**: Automatically generates webhook URL for submission
- **SQL Query Processing**: Executes a complex SQL join query to extract employee data
- **REST Client**: Uses Spring's RestTemplate for HTTP communication

## Prerequisites

- Java 8 or higher
- Maven 3.6+
- Spring Boot 2.x or higher

## Project Structure

```
src/main/java/com/Vansh/BajajFinservTest2/
├── BajajFinservTest2Application.java    # Main application class
```

```
src/main/resources/
├── application.properties                 # Spring Boot configuration
```

## How to Run

### Using Maven

```bash
# Build the project
mvn clean install

# Run the application
mvn spring-boot:run
```

### Using Command Line

```bash
# Build JAR
mvn clean package

# Run JAR
java -jar target/BajajFinservTest2-0.0.1-SNAPSHOT.jar
```

### Using Windows

```powershell
# Run using Maven wrapper (Windows)
mvnw.cmd spring-boot:run
```

## API Workflow

### Step 1: Generate Webhook
**Endpoint**: `https://bfhldevapigw.healthrx.co.in/hiring/generateWebhook/JAVA`

**Request Body**:
```json
{
  "name": "Vansh Asnani",
  "regNo": "ADT23SOCB1573",
  "email": "vanshasnani2802@gmail.com"
}
```

**Response**:
- `webhook`: URL to submit the final answer
- `accessToken`: Authorization token for submission

### Step 2: Submit SQL Query
**Endpoint**: Dynamically obtained from webhook generation response

**Headers**:
- `Authorization`: Access token from Step 1
- `Content-Type`: application/json

**Request Body**:
```json
{
  "finalQuery": "SELECT query result..."
}
```

## SQL Query Details

The application executes the following query:

```sql
SELECT 
    p.AMOUNT AS SALARY, 
    CONCAT(e.FIRST_NAME, ' ', e.LAST_NAME) AS NAME, 
    TIMESTAMPDIFF(YEAR, e.DOB, CURDATE()) AS AGE, 
    d.DEPARTMENT_NAME 
FROM PAYMENTS p 
JOIN EMPLOYEE e ON p.EMP_ID = e.EMP_ID 
JOIN DEPARTMENT d ON e.DEPARTMENT = d.DEPARTMENT_ID 
WHERE DAY(p.PAYMENT_TIME) != 1 
ORDER BY p.AMOUNT DESC 
LIMIT 1;
```

**Purpose**: Retrieves the employee with the highest payment amount from payments not made on the 1st of the month, along with their name, age, and department.

## Configuration

Update the following in `BajajFinservTest2Application.java` if needed:

- `name`: Your full name
- `regNo`: Registration number
- `email`: Your email address
- `finalQuery`: The SQL query to submit

## Dependencies

Main dependencies (defined in `pom.xml`):
- Spring Boot Starter Web
- Spring Boot Starter
- RestTemplate (built-in)

## Output

The application will output:
```
Webhook: [generated webhook URL]
Token: [access token]
Response: [API response from webhook submission]
```

## Notes

- Ensure you have network access to the BajajFinserv API endpoint
- The application runs once on startup and exits after completion
- Keep your registration credentials and email address secure

## Author

- **Name**: Vansh Asnani
- **Registration Number**: ADT23SOCB1573
- **Email**: vanshasnani2802@gmail.com

## License

This project is created for Bajaj Finserv hiring assessment.


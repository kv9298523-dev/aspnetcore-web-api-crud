# Student Management REST API

**Task 03 – Web API with ASP.NET Core**

## Project Description
A beginner-friendly REST API built with ASP.NET Core Web API. It provides CRUD operations to create, read, update, and delete student records.

## Features
- GET: View all students or one student by ID.
- POST: Add a student.
- PUT: Update an existing student.
- DELETE: Delete a student.
- Model validation for name, email, and age.
- Swagger UI for testing API endpoints.
- Appropriate HTTP status codes.

## Technologies Used
- C#
- ASP.NET Core Web API
- .NET 8
- Swagger / OpenAPI

## Project Structure
- `Program.cs` - Configures the API and Swagger.
- `Models/Student.cs` - Student model and validation rules.
- `Controllers/StudentsController.cs` - CRUD API endpoints.
- `StudentManagementAPI.csproj` - Project configuration.

## How to Run
1. Install the .NET 8 SDK.
2. Open this project folder in Terminal.
3. Restore dependencies:

```bash
dotnet restore
```

4. Run the API:

```bash
dotnet run
```

5. Open the Swagger URL shown in the Terminal output. It will usually look like:

```text
https://localhost:7xxx/swagger
```

Use the exact HTTPS URL and port printed by your application.

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/students` | Get all students |
| GET | `/api/students/{id}` | Get one student |
| POST | `/api/students` | Add a student |
| PUT | `/api/students/{id}` | Update a student |
| DELETE | `/api/students/{id}` | Delete a student |

## Example POST / PUT JSON

```json
{
  "id": 0,
  "name": "Rahul Kumar",
  "email": "rahul@example.com",
  "age": 22
}
```

## Validation Rules
- Name is required and must contain 2 to 50 characters.
- Email is required and must be a valid email address.
- Age must be between 16 and 100.

## HTTP Status Codes
- `200 OK` - Successful GET request.
- `201 Created` - Student created successfully.
- `204 No Content` - Update or delete completed successfully.
- `400 Bad Request` - Input validation failed.
- `404 Not Found` - Student does not exist.

## Note
This project uses an in-memory list for simplicity. Student records reset when the application stops.

## Author
Abhishek Verma

#### **Requirements:**
1.  **Database Setup:**
    -   Use  **SQLite**  as the database for simplicity.
    -   Create an  `Employee`  table with the following fields:
        -   `id`  (Integer, Primary Key, Auto-increment)
        -   `name`  (String, Required)
        -   `email`  (String, Required, Unique)
        -   `department`  (String, Optional)
        -   `salary`  (Float, Optional)
        -   `join_date`  (Date, Optional)
            
2.  **FastAPI Application:**
    -   Use the  **FastAPI**  framework to create the REST APIs.
    -   Use  **Pydantic**  models for request and response validation.
    -   Use  **SQLAlchemy**  ORM for database interactions.
        
3.  **API Endpoints:**  
    Implement the following REST API endpoints:

    -   **Create Employee (POST):**
        -   Endpoint:  `/employees/`
        -   Description: Add a new employee to the database.
        -   Request Body: Employee details (`name`,  `email`,  `department`,  `salary`,  `join_date`).
        -   Response: Created employee details with  `id`.

    -   **Get All Employees (GET):**
        -   Endpoint:  `/employees/`
        -   Description: Retrieve a list of all employees.
        -   Response: List of employee objects.

    -   **Get Employee by ID (GET):**
        -   Endpoint:  `/employees/{employee_id}`
        -   Description: Retrieve details of a specific employee by their  `id`.
        -   Response: Employee details.

    -   **Update Employee (PUT):**
        -   Endpoint:  `/employees/{employee_id}`
        -   Description: Update details of an existing employee.
        -   Request Body: Updated employee details.
        -   Response: Updated employee details.
            
    -   **Delete Employee (DELETE):**
        -   Endpoint:  `/employees/{employee_id}`
        -   Description: Delete an employee by their  `id`.
        -   Response: Success message or status.


#### **Example Workflow:**
1.  **Setup:**
    -   Install dependencies:  `fastapi`,  `uvicorn`,  `sqlalchemy`,  `pydantic`.
    -   Create the SQLite database and  `Employee`  table.        
2.  **Run the Application:**
    -   Start the FastAPI application using  `uvicorn`.
    -   Access the API documentation at  `http://localhost:8000/docs`.        
3.  **Test the APIs:**
    -   Use tools like  **Postman**  or  **cURL**  to test the endpoints.
    -   Verify CRUD operations are working as expected.


Description
This is a simple E-Commerce Product Management System that needs to be created in ASP.NET 8 Core Web API, and where you must implement CRUD operations, authentication, and business logic.

Requirements
    1.	ASP.NET Core 8 Web API with MVC pattern.
    2.	Multi-Tier Architecture:
        o	API Layer (Controllers)
        o	Business Logic Layer (Services)
        o	Data Access Layer (Repositories)
    3.	Entity Framework Core for database integration.
    4.	SQL Server as the database.
    5.	Dependency Injection for service and repository layers.
    6.	DTOs (Data Transfer Objects) to ensure clean data models.
    7.	Swagger for API documentation.
    8.	Unit Testing for business logic.
    9.	Postman Collection for API testing.

Features to implement
    1.	User Authentication
      •	Register & Login API (JWT Authentication).
      •	Role-based authorization (Admin vs. Regular User).
    2. Product Management
      •	CRUD operations on Products:
        o	POST /api/products → Create a product.
        o	GET /api/products/{id} → Get product details.
        o	PUT /api/products/{id} → Update product details.
        o	DELETE /api/products/{id} → Delete a product.
    3. Category Management
      •	CRUD operations on Categories:
        o	Each product must be assigned to a category.
        o	Products should be filterable by category.
    4. Orders & Checkout (Optional)
      •	Implement order placement logic.
      •	Store order details in the database.

Technology Stack
    •	Backend: ASP.NET Core 8 Web API, C#
    •	Database: SQL Server, Entity Framework Core
    •	Testing: Postman, xUnit (optional)
    •	Authentication: JWT (JSON Web Tokens)



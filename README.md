# AssetSphere – Inventory Management System

A web application to manage an organisation's assets: add them, search and filter them, and keep the data correct with business rules. Built by a **team of 10** with ASP.NET Core MVC.

> **My part (individual contribution):** the Asset / Inventory module, covering asset CRUD, search, filtering, pagination and validation rules, built with a service-based architecture.

## Features (Asset module)

- Create, view, edit and delete assets (CRUD)
- Dynamic search and filtering across asset details
- Pagination for long asset lists
- Delete confirmation before an asset is removed
- Service layer (`AssetService`) so controllers stay small and the logic is easy to reuse

## Business rules and validation

- Asset code must be **unique** (duplicates are rejected with a clear message)
- Category dependency checks to protect data integrity
- Mandatory-field validation on the asset form

## Tech stack

| Layer | Technology |
|---|---|
| Backend | C#, ASP.NET Core MVC (.NET 10) |
| Data access | Entity Framework Core |
| Database | SQLite |
| Authentication | JWT |
| Frontend | HTML5, CSS3, JavaScript, Razor views |
| Tools | Git, GitHub, VS Code, Postman |

## Project structure

```
AssetSphere/
├── Controllers/   -> AssetController, CategoryController ...
├── Services/      -> AssetService (business logic)
├── Models/        -> Asset, Category ...
├── Data/          -> DbContext
├── Views/         -> Razor pages (Index, Create, Edit, Details, Delete)
└── wwwroot/       -> CSS and JavaScript
```


## Getting started

**You need:** .NET 10 SDK and Git.


git clone https://github.com/Rupa1806/AssetSphere
cd project folder
dotnet restore
dotnet run

**Demo login:** 
Admin:admin@demo.com
password:Admin@123
Executive:inventory@demo.com
password:Exec@123

## Screenshots
<img width="1920" height="1032" alt="Screenshot 2026-11-29 205353" src="https://github.com/user-attachments/assets/4dcc3f22-cdb2-4a3b-9da2-98465ddc1797" />



## What I learned

- Structuring an MVC app with a service layer and dependency injection
- Building dynamic search, filtering and paging with LINQ and Entity Framework Core
- Enforcing business rules in one place, and working with a team on GitHub

## Future improvements

- Unit tests for the validation rules
- Asset history (who changed what, and when)
- Export the asset list to CSV

## Team 7

Built by a team of 10. I worked on the Asset module.

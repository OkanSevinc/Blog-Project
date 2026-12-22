# Blog Project — ASP.NET Core MVC

A blog web application built with **ASP.NET Core MVC (.NET 5)** and **Entity Framework Core**, structured as a layered (N-tier) architecture.

![.NET](https://img.shields.io/badge/.NET%205-512BD4?style=flat&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)

## Features

- Blog list and blog detail pages
- Category list (view component)
- Comments on blog posts (view component)
- Writer registration

## Architecture

| Layer | Responsibility |
|---|---|
| `EntityLayer` | Domain entities: `Blog`, `Category`, `Comment`, `Writer`, `About`, `Contact` |
| `DataAccessLayer` | `DbContext`, EF Core migrations, generic repository (`IGenericDal<T>`) and entity-specific repositories |
| `BusinessLayer` | Service interfaces (`IBlogService`, …) and managers that hold business logic |
| `CoreLayer` | Shared building blocks |
| `MyBlogProject` | ASP.NET Core MVC web app: controllers, views, view components |

```
Controller  →  BusinessLayer (Manager)  →  DataAccessLayer (EF Repository)  →  SQL Server
```

## Getting started

1. Open `MyBlogProject/MyBlogProject.sln` in Visual Studio 2019+ (.NET 5 SDK).
2. Update the connection string in `DataAccessLayer/Concrete/Context.cs` to point to your SQL Server instance.
3. Create the database from the migrations:
   ```
   dotnet ef database update --project MyBlogProject/DataAccessLayer --startup-project MyBlogProject/MyBlogProject
   ```
4. Run the `MyBlogProject` web project.

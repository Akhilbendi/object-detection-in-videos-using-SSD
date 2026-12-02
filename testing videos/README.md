# LibraryInventoryApi

A RESTful Library Inventory API built with ASP.NET Core Web API, Entity Framework Core 8, and SQL Server. The API manages authors and books, supports case-insensitive searching, updates inventory, and processes book borrowing.

## 1. Technologies

- C# and ASP.NET Core Web API (`net8.0`)
- Controller-based API endpoints
- Entity Framework Core 8.0.34 (Code-First)
- SQL Server / SQL Server LocalDB
- Swagger / OpenAPI via Swashbuckle
- Postman Collection v2.1

> **Framework lifecycle note:** This project targets .NET 8 because the assignment explicitly requires it. Microsoft ended .NET 8 support on November 10, 2026. The project can still run on a machine with the .NET 8 runtime/SDK installed, but for a new production deployment, retarget to a currently supported .NET LTS release and update the EF Core/provider packages together.

## 2. Project structure

```text
LibraryInventoryApi/
├── LibraryInventoryApi.sln
├── README.md
├── Postman/
│   └── Library Inventory API Tests.postman_collection.json
└── LibraryInventoryApi/
    ├── Controllers/
    │   ├── AuthorsController.cs
    │   └── BooksController.cs
    ├── Data/
    │   └── LibraryDbContext.cs
    ├── DTOs/
    │   ├── AuthorBookResponseDto.cs (inside AuthorDetailsResponseDto.cs)
    │   ├── AuthorDetailsResponseDto.cs
    │   ├── AuthorResponseDto.cs
    │   ├── BookResponseDto.cs
    │   ├── CreateAuthorDto.cs
    │   ├── CreateBookDto.cs
    │   └── UpdateBookDto.cs
    ├── Exceptions/
    │   └── GlobalExceptionHandler.cs
    ├── Migrations/
    │   ├── 20261202120000_InitialCreate.cs
    │   ├── 20261202120000_InitialCreate.Designer.cs
    │   └── LibraryDbContextModelSnapshot.cs
    ├── Models/
    │   ├── Author.cs
    │   └── Book.cs
    ├── Properties/
    │   └── launchSettings.json
    ├── appsettings.json
    ├── LibraryInventoryApi.csproj
    └── Program.cs
```

## 3. Prerequisites

1. Visual Studio 2022 with the **ASP.NET and web development** workload.
2. .NET 8 SDK installed. In a terminal, verify with `dotnet --list-sdks`.
3. SQL Server LocalDB, SQL Server Express, or SQL Server Developer Edition.
4. SQL Server Management Studio (SSMS) to inspect the database.
5. Postman to import and run the verification collection.

**SSMS is a database management client; it does not install the SQL Server Database Engine by itself.** You need LocalDB, SQL Server Express, or another SQL Server instance installed and running.

## 4. Open the solution in Visual Studio 2022

1. Extract the ZIP file to a folder on your computer.
2. Open `LibraryInventoryApi.sln` in Visual Studio 2022.
3. Confirm that `LibraryInventoryApi` is the startup project.
4. Allow NuGet package restore to complete.
5. Build the solution using **Build > Build Solution**.

The project is configured for the LocalDB instance commonly installed with Visual Studio:

```text
Server=(localdb)\MSSQLLocalDB;Database=LibraryInventoryDb;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=True
```

If your SQL Server instance is different, edit the `LibraryDatabase` value in `LibraryInventoryApi/appsettings.json` before running the migration.

### Common connection string alternatives

**SQL Server Express:**

```text
Server=.\SQLEXPRESS;Database=LibraryInventoryDb;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=true
```

**Default local SQL Server instance:**

```text
Server=localhost;Database=LibraryInventoryDb;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=true
```

For a SQL login, use the server-provided login and password in the connection string. Do not commit real credentials to source control.

## 5. Apply the EF Core migration

The initial migration is already included in the project. You do not need to create another `InitialCreate` migration.

### Option A — Visual Studio Package Manager Console

1. Open **Tools > NuGet Package Manager > Package Manager Console**.
2. Set **Default project** to `LibraryInventoryApi`.
3. Run:

```powershell
Update-Database
```

### Option B — .NET CLI

Open a terminal in the `LibraryInventoryApi` project directory (the folder containing `LibraryInventoryApi.csproj`). If the EF command-line tool is not installed, install the matching tool version once:

```bash
dotnet tool install --global dotnet-ef --version 8.0.34
```

Then apply the migration:

```bash
dotnet restore
dotnet ef database update
```

To list the migrations known to the project:

```bash
dotnet ef migrations list
```

To create a later migration after changing the models:

```bash
dotnet ef migrations add YourMigrationName
dotnet ef database update
```

Do not run `Add-Migration InitialCreate` again unless you intentionally remove the included migration and rebuild the migration history.

## 6. Verify the database in SSMS

For LocalDB, open SSMS and connect using:

- **Server type:** Database Engine
- **Server name:** `(localdb)\MSSQLLocalDB`
- **Authentication:** Windows Authentication

After `Update-Database` succeeds, refresh **Databases**. You should see `LibraryInventoryDb`, containing:

- `dbo.Authors`
- `dbo.Books`
- `dbo.__EFMigrationsHistory`

The `Books` table has a foreign key to `Authors`, a unique index on ISBN, and check constraints for the published year and available copies.

You can also check whether LocalDB is installed by running `sqllocaldb info` in a Developer Command Prompt. If `(localdb)\MSSQLLocalDB` cannot be found, check that SQL Server LocalDB is installed. If you use SQL Server Express or another instance, update the connection string and connect to that same instance in SSMS.

## 7. Run the API

In Visual Studio, select the `LibraryInventoryApi` launch profile and press **F5** or **Ctrl+F5**. The configured addresses are:

- Swagger UI: `https://localhost:7145/swagger`
- HTTP API base URL: `http://localhost:5145`
- HTTPS API base URL: `https://localhost:7145`

Swagger is enabled in the Development environment. The database must be created by applying the migration before testing data endpoints.

## 8. API endpoint reference

| Verb | Route | Purpose | Success response |
|---|---|---|---|
| POST | `/api/authors` | Create an author | 201 Created |
| GET | `/api/authors` | List authors with book counts | 200 OK |
| GET | `/api/authors/{id}` | Get an author with nested book details | 200 OK |
| POST | `/api/books` | Create a book for an existing author | 201 Created |
| GET | `/api/books` | List books; optional `?search=clean` filter | 200 OK |
| GET | `/api/books/{id}` | Get one book with `AuthorName` | 200 OK |
| PUT | `/api/books/{id}` | Update title, published year, and available copies | 204 No Content |
| PATCH | `/api/books/{id}/borrow` | Borrow one available copy | 200 OK |
| DELETE | `/api/books/{id}` | Delete a book | 204 No Content |

Not-found resources return 404. Invalid request data and out-of-stock borrowing return 400. Duplicate ISBN values are rejected with 400. Unexpected exceptions are logged server-side and returned as a generic ProblemDetails response without exposing exception details.

### Example request bodies

**Create author — `POST /api/authors`**

```json
{
  "fullName": "Robert C. Martin",
  "country": "USA"
}
```

**Create book — `POST /api/books`**

```json
{
  "title": "Clean Code",
  "isbn": "9780132350884",
  "publishedYear": 2008,
  "availableCopies": 3,
  "authorId": 1
}
```

**Update book — `PUT /api/books/1`**

```json
{
  "title": "Clean Code - Updated",
  "publishedYear": 2008,
  "availableCopies": 1
}
```

## 9. Postman verification

The exported collection is located at:

`Postman/Library Inventory API Tests.postman_collection.json`

1. Start the API and make sure the database migration has been applied.
2. In Postman, choose **Import** and select the collection JSON file.
3. Open the collection variables and set `baseUrl` to the address used by your running API. The default is `https://localhost:7145`.
4. If Postman reports a local HTTPS certificate error, either disable SSL certificate verification in Postman's Settings for local testing or use a trusted development certificate. Do not disable certificate validation for production APIs.
5. Run the collection with the Collection Runner, from top to bottom. The collection captures created author and book IDs and reuses them in later requests.

The collection includes these eight assignment scenarios:

1. Create two authors and check their 201 responses and Location headers.
2. Submit an empty author name and verify automatic 400 validation.
3. Create three books, then try to create one with an invalid AuthorId.
4. Search using uppercase and mixed-case text and verify case-insensitive results.
5. Update a book and retrieve it again to verify persistence.
6. Borrow the final available copy, then verify the next borrow returns 400 Out of Stock.
7. Delete a book, then verify that retrieving it returns 404.
8. Retrieve an author and verify that nested books are returned without circular JSON references.

The collection is sequential: run Test 1 and Test 3 before later tests that depend on the saved IDs. To rerun the full collection, either change the sample ISBNs in the create-book requests or remove the sample books/authors and recreate the database. ISBN values are unique, so sending the same create requests against an already populated database will correctly return 400 for duplicate ISBNs.

## 10. Implementation notes

- Controllers return DTOs, never EF Core entity instances.
- `[ApiController]` automatically returns 400 responses for invalid DTO input.
- Read-only queries use `AsNoTracking()`.
- Database calls use `async`/`await` and accept `CancellationToken` where relevant.
- Author-to-book relationships are configured in `LibraryDbContext`.
- The ISBN unique index and database check constraints reinforce application validation.
- The book borrow endpoint checks stock before decrementing it and saving asynchronously.
- The global exception handler returns generic ProblemDetails for unexpected failures.

## 11. Scope notes

The repository pattern and pagination were optional stretch goals in the assignment and are not included; the controllers use the registered `LibraryDbContext` directly to keep this exercise focused on EF Core and asynchronous API development. No author delete endpoint was specified.

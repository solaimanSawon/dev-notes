# SQL Server stored procedures

Keep business rules that touch many tables inside one procedure with a
transaction, so a half-finished save never reaches the database.
Always return a clear status code the UI can show to the user.

# 1. Create a new folder (optional)
mkdir MyFirstAspNetCoreWebApi
cd MyFirstAspNetCoreWebApi

# 2. Create the ASP.NET Core Web API project
dotnet new webapi -n MyFirstAspNetCoreWebApi --no-https false --auth None

# 3. Move into the project directory
cd MyFirstAspNetCoreWebApi

# 4. Confirm OpenAPI (Swagger) is enabled (it is by default for 'webapi' template)
# You can check Program.cs to ensure builder.Services.AddEndpointsApiExplorer() and AddSwaggerGen() are present.

# 5. Restore and build the project
dotnet restore
dotnet build

# 6. Run the project (it will use HTTPS by default)
dotnet run
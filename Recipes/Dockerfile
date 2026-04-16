# Build stage
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

COPY ["Recipes/Recipes.csproj", "Recipes/"]
RUN dotnet restore "Recipes/Recipes.csproj"

COPY . .
RUN dotnet publish "Recipes/Recipes.csproj" \
    -c Release \
    -o /app/out \
    --no-restore

# Runtime stage
FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app/out .
EXPOSE 8080
ENV ASPNETCORE_URLS=http://+:8080
ENTRYPOINT ["dotnet", "Recipes.dll"]

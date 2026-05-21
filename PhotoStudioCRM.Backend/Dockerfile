# === Этап 1: сборка проекта ===
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Сначала копируем только .csproj — кеш restore не ломается при правке кода
COPY *.csproj ./
RUN dotnet restore

# Теперь копируем весь исходный код и публикуем
COPY . ./
RUN dotnet publish -c Release -o /app/publish

# === Этап 2: финальный образ для запуска ===
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app

COPY --from=build /app/publish ./

EXPOSE 8080
ENV ASPNETCORE_URLS=http://+:8080
ENV ASPNETCORE_ENVIRONMENT=Development

ENTRYPOINT ["dotnet", "PhotoStudioCRM.Backend.dll"]

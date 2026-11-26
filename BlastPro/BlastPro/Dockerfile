# BlastPro MVC site, container image for Render (or any Docker host).
# Build context is this folder: docker build -t blastpro-mvc .
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY BlastPro.Mvc.csproj ./
RUN dotnet restore BlastPro.Mvc.csproj
COPY . ./
RUN dotnet publish BlastPro.Mvc.csproj -c Release -o /app --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:10.0
# PDF reports need a real font on Linux (see Services/ReportPdfBuilder.cs).
RUN apt-get update \
    && apt-get install -y --no-install-recommends fonts-liberation \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY --from=build /app ./
# Render terminates HTTPS and forwards plain HTTP, so trust its X-Forwarded-* headers.
ENV ASPNETCORE_HTTP_PORTS=8080 \
    ASPNETCORE_FORWARDEDHEADERS_ENABLED=true
EXPOSE 8080
ENTRYPOINT ["dotnet", "BlastPro.Mvc.dll"]

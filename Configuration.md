The `application.yml` file contains the core configuration for the API.  Here's a breakdown of the key configuration sections:

*   **`server`:**
    *   `port`:  The port on which the API will listen (default: 8080).
    *   `servlet.context-path`: The base path for the API endpoints (default: `/api`).
*   **`springdoc`:**
    *   `api-docs.path`:  The path for the OpenAPI documentation (default: `/api-docs`).
    *   `swagger-ui.path`: The path for the Swagger UI (default: `/swagger`).  Access Swagger UI at `http://localhost:8080/api/swagger`.
*   **`spring.mvc.pathmatch.matching-strategy`:** Set to `ant_path_matcher`.
*   **`weather-sources`:** This section configures the weather data sources.
    *   `base-map-url`: The URL for the base map tiles.
    *   `base-map-zoom-level`: The zoom level for the base map.
    *   `base-map-size`:  The size (in pixels) of the base map tiles.
    *   `user-agent`: The user agent string used for HTTP requests.
    *   `tile-radars`: A list of tile radar configurations.  Each entry defines a weather radar source:
        *   `name`: The name of the radar source.
        *   `imagery`: A list of imagery configurations (e.g., forecast for different time intervals).
            *   `name`: Name of the imagery (e.g., "Forecast 15 minutes").
            *   `url`: The URL for the radar tiles.  This URL can contain placeholders for dynamic values (e.g., timestamp).
            *   `method`: HTTP method (GET, POST, etc.).
            *   `body`: Request body.
            *   `body-content-type`: Content type of the request body.
        *   `zoom-level`: The zoom level for the radar tiles.
        *   `opacity`:  The opacity of the radar tiles when overlayed on the base map.
        *   `size`: The size (in pixels) of the radar tiles.
        *   `pixel-tolerance-radius`: The radius around a coordinate's pixel used for weather condition matching.
        *   `headers`: HTTP headers to include in the request.
        *   `templates`: A map of SpEL expressions used to dynamically generate URL parameters (e.g., timestamp).  This is crucial for fetching the latest radar data.
        *   `legend`: A map of color codes to weather conditions.  This is used to interpret the radar tile data.
    *   `web-scrapers`: Configuration for web scraping services.
        *   `user-agent`: The user agent string for web scraping requests.
        *   `meteoblue`: Configuration for the Meteoblue example scraper.
            *   `enabled`:  A boolean indicating whether the scraper is enabled.
            *   `forecasts`: A list of forecast configurations.
                *   `name`: The name of the forecast.
                *   `url`: The URL to scrape.  Placeholders can be used for latitude and longitude.
                *   `timeframe`:  `TODAY` or `TOMORROW`.
            *   `legend`: A map of weather descriptions to standardized weather conditions.
        *   `meteociel`: Configuration for the Meteociel example scraper.
            *   `enabled`: A boolean indicating whether the scraper is enabled.
            *   `geolocation-method`: HTTP method for geolocation.
            *   `geolocation-content-type`: Content type for geolocation.
            *   `geolocation-url`: URL for geolocation.
            *   `geolocation-body`: Body for geolocation.
            *   `forecasts`: A list of forecast configurations.
                *   `name`: The name of the forecast.
                *   `url`: The URL to scrape.  `{location-id}` is a placeholder that needs to be retrieved from the geolocation endpoint.
                *   `timeframe`:  `MULTIPLE_DAYS`.
            *   `legend`: A map of weather descriptions to standardized weather conditions.

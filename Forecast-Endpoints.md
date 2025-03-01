## Get Raw Forecast
**Endpoint**: `/forecast/raw`  
**Method**: `GET`  
**Description**: Fetch raw weather forecast data for a specific location.  
**Parameters**:
- `latitude` (String): Latitude of the location.
- `longitude` (String): Longitude of the location.
- `timeframe` (String): Timeframe for the forecast (e.g., `TODAY`, `TOMORROW`).

**Example Request**:
```bash
GET /api/forecast/raw?latitude=48.8566&longitude=2.3522&timeframe=TODAY
```

**Response:** A JSON object containing a list of `ForecastSource` objects, each containing a list of `Forecast` objects.
*   **ForecastSource:**
    *   `name`: The name of the forecast source.
    *   `forecasts`: A list of `Forecast` objects.
*   **Forecast:**
    *   `date`: The date and time of the forecast.
    *   `weatherCondition`: The weather condition.

---

## Get Matched Forecast
**Endpoint**: `/forecast/weatherMatch`  
**Method**: `GET`  
**Description**: Fetch weather forecasts that match specific weather conditions.  
**Parameters**:
- `latitude` (String): Latitude of the location.
- `longitude` (String): Longitude of the location.
- `timeframe` (String): Timeframe for the forecast.
- `weatherTypes` (List<String>): List of weather conditions to match (e.g., `rain`, `snow`).

**Example Request**:
```bash
GET /api/forecast/weatherMatch?latitude=48.8566&longitude=2.3522&timeframe=TODAY&weatherTypes=rain,storm
```

**Response:** A JSON object containing a map of weather types to `ForecastMatch` objects, indicating whether a match was found for each type.
*   **ForecastMatch:**
    *   `matched`: A boolean indicating whether the forecast matched the specified weather type.
    *   `matchedForecasts`: A list of forecast names that matched the specified weather type.
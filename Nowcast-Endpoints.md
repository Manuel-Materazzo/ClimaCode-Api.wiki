## Get Raw Nowcast
**Endpoint**: `/nowcast/raw`  
**Method**: `GET`  
**Description**: Fetch raw weather nowcast data for a specific location.  
**Parameters**:
- `latitude` (String): Latitude of the location.
- `longitude` (String): Longitude of the location.

**Example Request**:
```bash
GET /api/nowcast/raw?latitude=48.8566&longitude=2.3522
```

**Response:**  A JSON object containing a list of `NowcastSource` objects, each containing a list of `Nowcast` objects.

*   **NowcastSource:**
    *   `sourceName`: The name of the weather radar source.
    *   `nowcast`: A list of `Nowcast` objects.
*   **Nowcast:**
    *   `imageryName`: The name of the radar imagery.
    *   `areaWeatherCoinditions`: A map of area weather conditions.
    *   `pointWeatherCondition`: Point weather condition.

---

### Get Matched Nowcast
**Endpoint**: `/nowcast/weatherMatch`  
**Method**: `GET`  
**Description**: Fetch nowcasts that match specific weather conditions.  
**Parameters**:
- `latitude` (String): Latitude of the location.
- `longitude` (String): Longitude of the location.
- `weatherTypes` (List<String>): List of weather conditions to match.

**Example Request**:
```bash
GET /api/nowcast/weatherMatch?latitude=48.8566&longitude=2.3522&weatherTypes=rain,storm
```

**Response:** A JSON object containing a map of weather types to `NowcastMatch` objects, indicating whether a match was found for each type.

*   **NowcastMatch:**
    *   `areaMatched`: A boolean indicating whether the area weather matched the specified type.
    *   `pointMatched`: A boolean indicating whether the point weather matched the specified type.
    *   `matchedForecasts`: A list of forecast names that matched the specified weather type.

---

## Get Radar Image
**Endpoint**: `/nowcast/radarImage`  
**Method**: `GET`  
**Description**: Fetch radar imagery for a specific location.  
**Parameters**:
- `latitude` (String): Latitude of the location.
- `longitude` (String): Longitude of the location.
- `name` (String): Name of the radar image to retrieve.

**Example Request**:
```bash
GET /api/nowcast/radarImage?latitude=48.8566&longitude=2.3522&name=Forecast 15 minutes
```

**Response:** A PNG image of the radar.
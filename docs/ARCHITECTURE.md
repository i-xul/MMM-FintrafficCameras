# Architecture

## Overview

MMM-FintrafficCameras is a MagicMirror² module for displaying Finnish road
weather camera images together with related road weather observations.

The module uses Fintraffic's Digitraffic APIs as its data source.

The v0.1 implementation is based on a user-configured list of road weather
camera station IDs and an interactive camera overlay.

The architecture separates browser-side rendering and user interaction
from server-side API communication and data normalization.

No additional npm packages or persistent local data storage are required.

## Module components

### MMM-FintrafficCameras.js

The browser-side MagicMirror² module is responsible for:

- module configuration and default values
- opening and closing the camera overlay
- camera station selection
- camera preset selection
- camera image rendering
- road weather observation rendering
- automatic image and data refresh timers
- socket communication with the node helper
- loading and error states
- preservation of previously retrieved data during refresh failures

The user interface is generated using native DOM elements.

### node_helper.js

The server-side node helper is responsible for:

- receiving camera data requests from the frontend
- extracting configured camera station IDs
- retrieving camera station metadata
- filtering available camera presets
- retrieving related road weather observations
- retrieving precipitation type descriptions
- normalizing API responses
- logging API errors
- returning processed data to the frontend

HTTP requests are performed using the native Node.js `fetch` function.

### MMM-FintrafficCameras.css

The stylesheet defines the appearance and layout of:

- the module button
- the camera overlay
- the camera selection buttons
- the camera preset buttons
- the selected camera image
- the road weather information panel
- loading and error messages
- data attribution

The stylesheet uses the `mmm-fintraffic-cameras` class prefix to reduce
conflicts with other MagicMirror² modules.

## System architecture

```mermaid
flowchart TD
    A["MagicMirror² configuration"] --> B["MMM-FintrafficCameras.js"]
    B --> C["Camera overlay and user interface"]
    D["MMM-FintrafficCameras.css"] --> C
    B -->|Socket request| E["node_helper.js"]
    E -->|Socket response| B
    E --> F["Digitraffic camera API"]
    E --> G["Digitraffic weather API"]
    E --> H["Digitraffic sensor API"]
    F --> E
    G --> E
    H --> E
    B -->|Direct JPEG request| I["Digitraffic camera image"]
    I --> C
```

Camera metadata, road weather observations and sensor descriptions are
retrieved by the server-side node helper.

Camera images are loaded directly by the browser using the image URLs
provided in the camera station metadata.

The node helper does not download, proxy or store camera images.

## Configuration model

The module provides three configuration options:

| Option | Default |
| --- | --- |
| `cameras` | `[]` |
| `imageRefreshInterval` | `60000` |
| `dataRefreshInterval` | `300000` |

Camera station IDs can be provided as strings or as objects containing
an ID and an optional custom label.

Custom labels are used in the camera station selector. The camera name
displayed inside the selected camera view is retrieved from the API.

Road weather station IDs do not need to be configured manually.

The associated weather station is determined using the
`nearestWeatherStationId` property provided by the camera station API.

See [README.md](../README.md) for installation instructions and a complete
configuration example.

## Socket communication

Communication between the frontend and the node helper uses MagicMirror²
socket notifications.

| Notification | Direction | Purpose |
| --- | --- | --- |
| `FINTRAFFIC_GET_CAMERAS` | Frontend to node helper | Request camera and road weather data |
| `FINTRAFFIC_CAMERAS` | Node helper to frontend | Return normalized camera data |
| `FINTRAFFIC_CAMERAS_ERROR` | Node helper to frontend | Report a failed data request |

The request contains the configured camera list.

A successful response contains an array of normalized camera objects.

An unsuccessful response contains an error message.

The frontend ignores incoming socket notifications while the camera
overlay is closed.

## API communication

The module uses the following Digitraffic API endpoints.

| Endpoint | Purpose |
| --- | --- |
| `/api/weathercam/v1/stations/{id}` | Camera station metadata |
| `/api/weather/v1/stations/{id}/data` | Current road weather observations |
| `/api/weather/v1/sensors` | Sensor metadata and value descriptions |

All server-side API requests use the following base URL:

    https://tie.digitraffic.fi

The node helper identifies its API requests using the following HTTP header:

    Digitraffic-User: i-xul/MMM-FintrafficCameras

The `fetchJson()` method provides a shared implementation for JSON requests
and HTTP response validation.

Unsuccessful HTTP responses are converted into errors containing the HTTP
status code and request URL.

## Data retrieval flow

When the frontend requests camera data, the node helper performs the
following operations:

1. Extract camera station IDs from the configured camera list.
2. Retrieve precipitation type descriptions from the sensor API.
3. Retrieve camera station metadata for each configured camera.
4. Filter camera presets according to their collection status.
5. Retrieve current observations from each associated road weather station.
6. Normalize camera metadata and road weather observations.
7. Return the resulting camera array to the frontend.

Camera station retrieval is performed concurrently using `Promise.all()`.

For each camera station, the related road weather observations are
retrieved after the camera metadata has been received.

```mermaid
flowchart TD
    A["Configured camera IDs"] --> B["Retrieve precipitation descriptions"]
    B --> C["Retrieve camera station metadata"]
    C --> D["Filter available camera presets"]
    C --> E{"nearestWeatherStationId available?"}
    E -->|Yes| F["Retrieve current road weather observations"]
    E -->|No| G["Camera without weather observations"]
    F --> H["Normalize sensor values"]
    D --> I["Normalized camera object"]
    H --> I
    G --> I
    I --> J["Return camera array to frontend"]
```

## Camera data model

Each normalized camera object contains the following properties.

| Property | Description |
| --- | --- |
| `id` | Camera station ID |
| `name` | Camera station name, preferably in Finnish |
| `municipality` | Municipality associated with the camera station |
| `nearestWeatherStationId` | Associated road weather station ID |
| `presets` | Array of available camera presets |
| `weather` | Normalized road weather observations, when retrieved |

Each camera preset contains:

| Property | Description |
| --- | --- |
| `id` | Camera preset ID |
| `name` | Preset presentation name |
| `imageUrl` | Camera image URL |
| `resolution` | Image resolution |
| `direction` | Camera direction |

Only presets with an active `inCollection` value are included.

Camera stations and camera presets are treated as separate concepts because
a single camera station can provide multiple views or directions.

## Road weather data normalization

The node helper converts the sensor observation array into a map indexed
by sensor ID.

Individual sensor values are retrieved using their numeric identifiers.

Missing values are represented as `null`.

The normalized weather object also includes the road weather station ID
and the API-provided `dataUpdatedTime` timestamp.

### Supported sensors

| Sensor ID | Normalized property | Observation |
| --- | --- | --- |
| 1 | `airTemperature` | Air temperature |
| 3 | `roadTemperature` | Road surface temperature |
| 27, 28 | `roadCondition` | Road surface condition |
| 16 | `windSpeed` | Wind speed |
| 17 | `windGust` | Wind gust |
| 18 | `windDirection` | Wind direction |
| 23 | `precipitationIntensity` | Precipitation intensity |
| 25 | `precipitationType` | Precipitation type |
| 26 | `visibility` | Visibility |
| 215 | `precipitation24h` | 24-hour precipitation total |

### Road surface condition

Road surface condition is retrieved from the following sensors:

- `KELI_1` (ID 27)
- `KELI_2` (ID 28)

Sensor 27 is preferred, with sensor 28 used as a fallback.

A road surface condition observation is accepted when:

- the sensor observation exists
- its numeric value is between 1 and 9
- a Finnish sensor value description is available

The first observation satisfying these conditions is used.

The supported road surface condition descriptions are:

| Value | Finnish description |
| --- | --- |
| 1 | Kuiva |
| 2 | Kostea |
| 3 | Märkä |
| 4 | Märkä ja suolattu |
| 5 | Kuura |
| 6 | Lumi |
| 7 | Jää |
| 8 | Todennäköisesti kostea ja suolainen |
| 9 | Sohjoinen |

A sensor value of 0 indicates a sensor fault and is not displayed.

If neither sensor provides a valid observation, the normalized road
surface condition is set to `null`.

Descriptions are retrieved directly from the
`sensorValueDescriptionFi` property in the current observation response.

### Precipitation type

Precipitation type is retrieved from sensor ID 25.

The node helper retrieves the sensor's value descriptions from the
Digitraffic sensor metadata endpoint.

A mapping between numeric sensor values and Finnish descriptions is
created using `sensorValueDescriptions`.

The numeric precipitation type observation is converted into its
corresponding Finnish description.

Missing observations and unknown precipitation type values are represented
as `null`.

Precipitation type descriptions are currently retrieved during every
camera data request. They are not cached between requests.

## Frontend state management

The frontend maintains the following runtime state.

| Property | Purpose |
| --- | --- |
| `overlayOpen` | Indicates whether the camera overlay is open |
| `cameraData` | Stores the latest successful camera data response |
| `selectedCameraId` | Identifies the selected camera station |
| `selectedPresetId` | Identifies the selected camera preset |
| `errorMessage` | Stores the current API error message |
| `imageRefreshTimer` | Stores the image refresh interval handle |
| `dataRefreshTimer` | Stores the data refresh interval handle |

### Opening the overlay

Opening the overlay:

1. Sets the overlay state to open.
2. Clears previously stored camera data, selections and errors.
3. Sends an initial camera data request.
4. Starts the image refresh timer.
5. Starts the data refresh timer.
6. Updates the module DOM.

A loading message is displayed until camera data has been received.

### Closing the overlay

Closing the overlay:

1. Sets the overlay state to closed.
2. Stops the image refresh timer.
3. Stops the data refresh timer.
4. Updates the module DOM.

No new periodic API requests are initiated while the overlay is closed.

Requests already in progress are not explicitly cancelled.

### Camera and preset selection

The first available camera is selected automatically when no valid
camera selection exists.

The first available preset is selected automatically when no valid
preset selection exists.

Changing the selected camera resets the preset selection.

Camera and preset selections are preserved during successful data
refreshes when the corresponding IDs remain available.

The camera station selector is displayed only when more than one
camera station is available.

## Automatic refresh behaviour

Image refresh and camera data refresh are implemented as separate
mechanisms.

### Camera image refresh

The default image refresh interval is 60 seconds.

The image refresh timer:

- verifies that the overlay is open
- locates the current camera image element
- identifies the selected camera preset
- updates the image source URL

A timestamp query parameter is appended to the image URL:

    ?t=<current timestamp>

This changes the image URL to avoid reusing a previously cached image.

The image refresh operation does not request new camera metadata or
road weather observations from the node helper.

### Camera and weather data refresh

The default data refresh interval is five minutes.

The data refresh timer sends a new `FINTRAFFIC_GET_CAMERAS` notification
containing the configured camera list.

The node helper retrieves updated camera metadata, precipitation type
descriptions and road weather observations.

After a successful response, the frontend replaces the stored camera
data and updates the DOM.

Because the camera view is recreated during this operation, a successful
data refresh can also cause the selected JPEG image to be reloaded.

### Disabling automatic refresh

Either automatic refresh mechanism can be disabled independently by
setting its configured interval to zero or a negative value.

Disabling automatic refresh does not prevent the initial data request
when the overlay is opened.

## User interface architecture

The frontend generates the camera overlay as a child of the module's
DOM wrapper.

The overlay contains:

- a close button
- a title
- a content area
- a camera station selector, when applicable
- a camera name
- camera preset selection buttons
- the selected camera image
- a road weather information panel
- error or warning messages, when applicable
- Fintraffic data attribution

The overlay uses fixed positioning and covers the viewport under normal
layout conditions.

The content panel has:

- a width of 85 percent
- a maximum width of 700 pixels
- a maximum height of `calc(100vh - 40px)`
- vertical scrolling when required
- hidden horizontal overflow

Camera station selection and road weather observations use
three-column CSS grids.

Camera preset buttons use a wrapping flex layout.

Camera images preserve their aspect ratio and have a maximum height
of 720 pixels.

The current user interface is in Finnish.

### Weather value formatting

Numeric weather values are formatted using the `fi-FI` locale with
a maximum of one decimal place.

Wind direction is displayed in degrees together with one of eight
compass directions:

    N, NE, E, SE, S, SW, W, NW

Missing weather observations are omitted from the weather panel.

Text descriptions are displayed without numeric formatting.

The weather panel displays the API-provided `dataUpdatedTime` timestamp
when available, formatted using the Finnish locale.

## Error handling

### API request failures

API request failures are logged by the node helper.

The node helper sends a `FINTRAFFIC_CAMERAS_ERROR` notification containing
the error message.

If no camera data has been retrieved successfully, the frontend displays
the error instead of the camera view.

If camera data is already available, the previous data is preserved and
a warning is displayed below the camera view.

A subsequent successful response clears the error message.

### Missing camera stations and presets

If the returned camera array is empty, the frontend displays a message
indicating that no cameras were found.

If a selected camera has no available presets, the frontend displays
an appropriate message.

Related road weather observations remain visible when available,
even if the camera has no available presets.

### Camera image failures

Camera images use browser-side `load` and `error` event handlers.

When an image fails to load:

- the image element is hidden
- a camera image unavailable message is displayed

When an image loads successfully:

- the image element is displayed
- the unavailable image message is hidden

The image refresh timer can attempt to reload the image during
subsequent refresh intervals.

### Missing weather observations

Missing or undefined weather values are omitted individually.

A weather station is not required to provide every supported sensor
for the weather panel to be displayed.

Invalid road surface condition observations are handled separately
during server-side normalization.

## Data attribution

The camera overlay includes the following attribution:

    Lähde: Fintraffic / Digitraffic

Road weather camera images and observations are provided by Fintraffic
through the Digitraffic service.

The module's MIT License is separate from the licensing conditions
applicable to external Digitraffic data.

## Verified historical API behaviour

Historical road weather observations were investigated during the
initial API prototype.

Sensor-specific road weather history is available for a requested
time range.

The prototype verified a 24-hour query for a single sensor. The tested
station returned approximately five-minute measurement intervals.

Historical values contain:

- sensor ID
- station ID
- measurement time
- value

Historical values do not contain the full sensor metadata available
in the current observation response.

Sensor IDs therefore need to be associated with their corresponding
sensor metadata when historical data is used.

Historical data retrieval and graph rendering are not implemented
in v0.1.

These prototype findings provide the foundation for the planned
v0.2 historical road weather features.

## Current limitations

The following limitations are known in the v0.1 implementation.

### API failure isolation

Camera station requests are grouped using `Promise.all()`.

A failed camera metadata or weather observation request can therefore
cause the entire camera data request to fail.

Individual camera failures are not yet isolated from other configured
camera stations.

### Sensor metadata caching

Precipitation type descriptions are retrieved during every camera
data request.

Caching these descriptions could reduce unnecessary API requests.

### Image reloads during data refresh

Successful camera data refreshes recreate the camera view.

This can cause an additional JPEG image request even when the
independent image refresh interval has not elapsed.

### Overlay positioning

The overlay is currently rendered inside the MagicMirror² module's
DOM wrapper rather than directly under the document body.

Its positioning and stacking behaviour can therefore be affected by
MagicMirror² regions, other modules and custom CSS.

In particular, CSS transforms applied to an ancestor element can
change the containing block of the fixed-position overlay.

Depending on the MagicMirror² layout, local CSS adjustments may
be required to prevent overlapping regions from blocking access
to the camera button.

Making the overlay independent of its MagicMirror² region is a
possible future improvement.

### API response validation

The current implementation handles missing individual sensor values
and unsuccessful HTTP responses.

More comprehensive validation of incomplete or unexpected API
response structures remains a possible improvement.

### Request lifecycle

Closing the overlay stops future periodic requests but does not
cancel requests already in progress.

The current implementation does not explicitly prevent overlapping
data requests or associate responses with a particular overlay session.

## Design principles

- Use official Fintraffic and Digitraffic data sources.
- Keep module configuration simple.
- Avoid requiring manually configured road weather station IDs.
- Keep server-side API retrieval separate from browser-side rendering.
- Avoid unnecessary local data storage.
- Avoid continuous API requests while the overlay is closed.
- Do not assume identical sensor availability between stations.
- Preserve previously retrieved data during temporary API failures.
- Support both touchscreen and desktop browser interaction.
- Keep the architecture extensible for future historical data features.

## Future extensions

The architecture is intended to support later development of:

- 24-hour air temperature graphs
- 24-hour road surface temperature graphs
- precipitation history
- historical camera images
- additional road weather measurements
- configurable weather panel fields
- map-based camera discovery
- larger camera directories
- improved camera browsing and filtering
- localization

See [ROADMAP.md](ROADMAP.md) for planned development stages.
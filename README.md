# MMM-FintrafficCameras

A MagicMirror² module for displaying Finnish road weather camera images and
related road weather observations using Fintraffic's Digitraffic APIs.

The module provides an interactive camera overlay designed for both touchscreen
and desktop browser use.

## Project status

The core functionality of v0.1 has been implemented and tested.

The project is currently in the documentation and initial release preparation
stage.

## Features

- Configurable list of Finnish road weather camera stations
- Optional custom labels for camera stations
- Button for opening the camera interface
- Camera station selection
- Selection between available camera presets
- Large camera image overlay
- Automatic camera image refresh
- Current road weather observations from the nearest associated weather station
- Automatic road weather data refresh
- Graceful handling of unavailable measurements and camera images
- Loading and error states
- Preservation of previously loaded data when a refresh fails
- Scrollable overlay for smaller displays
- Fintraffic data attribution
- No continuous API requests while the camera overlay is closed

The current user interface is in Finnish.

## Tested environment

The module has been tested with:

- Raspberry Pi 4
- MagicMirror² 2.37.0
- Node.js 22.17.0
- 800 × 1280 portrait touchscreen
- Desktop browser access

These versions represent the tested environment rather than minimum
requirements.

## Installation

Navigate to your MagicMirror² modules directory:

```bash
cd ~/MagicMirror/modules
```

Clone the repository:

```bash
git clone https://github.com/i-xul/MMM-FintrafficCameras.git
```

No additional npm packages are required.

Add the module to the `modules` array in your MagicMirror²
`config/config.js` file using the configuration example below.

Restart MagicMirror² after saving the configuration.

## Configuration

### Example configuration

```javascript
{
	module: "MMM-FintrafficCameras",
	position: "top_right",
	config: {
		cameras: [
			{
				id: "C01578",
				label: "Kehä III / Tuusulanväylä"
			},
			{
				id: "C01513",
				label: "Kehä I / Pakila"
			},
			{
				id: "C01532",
				label: "Lahdenväylä / Leppäkorpi"
			}
		],
		imageRefreshInterval: 60 * 1000,
		dataRefreshInterval: 5 * 60 * 1000
	}
},
```

### Configuration options

| Option | Default | Description |
| --- | --- | --- |
| `cameras` | `[]` | List of configured road weather camera stations. |
| `imageRefreshInterval` | `60000` | Camera image refresh interval in milliseconds. |
| `dataRefreshInterval` | `300000` | Camera metadata and road weather data refresh interval in milliseconds. |

Camera station IDs can be configured as strings or as objects containing
an `id` and an optional custom `label`.

Camera station information is available through the
[Digitraffic road weather camera API](https://tie.digitraffic.fi/api/weathercam/v1/stations).

## Usage

1. Press the **Kelikamerat** button to open the camera overlay.
2. Select a configured camera station.
3. Select an available camera preset.
4. View the camera image and related road weather observations.
5. Close the overlay when finished.

Camera images and road weather observations are refreshed automatically
while the overlay is open.

Automatic refresh timers are stopped when the overlay is closed.

## Supported road weather observations

The module retrieves current observations from the nearest road weather
station associated with the selected camera station.

| Observation | Finnish label | Unit |
| --- | --- | --- |
| Air temperature | Ilma | °C |
| Road surface temperature | Tienpinta | °C |
| Road surface condition | Tienpinnan tila | — |
| Wind speed | Tuuli | m/s |
| Wind gust | Puuska | m/s |
| Wind direction | Tuulensuunta | Degrees and compass direction |
| Precipitation intensity | Sade | mm/h |
| Precipitation type | Sateen olomuoto | — |
| Visibility | Näkyvyys | km |
| 24-hour precipitation total | Sade 24 h | mm |

Only available observations are displayed.

The road surface condition is retrieved primarily from the `KELI_1`
sensor (ID 27), with `KELI_2` (ID 28) used as a fallback.

Unavailable or faulty road condition sensor readings are omitted.

Road surface condition and precipitation type descriptions are displayed
in Finnish.

## API usage

The module uses the following Fintraffic Digitraffic API endpoints:

| Endpoint | Purpose |
| --- | --- |
| `/api/weathercam/v1/stations/{id}` | Camera station metadata and available presets |
| `/api/weather/v1/stations/{id}/data` | Current road weather observations |
| `/api/weather/v1/sensors` | Sensor metadata and value descriptions |

Camera images are loaded using the image URLs provided by the camera
station API.

Camera metadata and road weather observations are retrieved by the
server-side node helper.

## Future development

Planned and possible future features include:

- 24-hour air temperature graphs
- 24-hour road surface temperature graphs
- Precipitation history
- Historical road weather camera images
- Additional road weather measurements
- Configurable weather panel fields
- Map-based camera discovery
- Improved camera browsing and filtering
- Localization

See [ROADMAP.md](docs/ROADMAP.md) for the planned development stages.

See [ARCHITECTURE.md](docs/ARCHITECTURE.md) for technical documentation.

## Data source

Road weather camera images and road weather observations are provided
by Fintraffic through the Digitraffic service.

- [Fintraffic](https://www.fintraffic.fi/)
- [Digitraffic](https://www.digitraffic.fi/)
- [Road traffic API documentation](https://www.digitraffic.fi/tieliikenne/)

The MIT License of this module does not replace the terms and licensing
conditions applicable to the external data provided by Digitraffic.

## License

This project is licensed under the [MIT License](LICENSE).

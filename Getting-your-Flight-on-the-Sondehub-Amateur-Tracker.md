**The SondeHub-Amateur tracker is still under early development, so this documentation is still a work-in-progress!**


## Accepted Telemetry / Modulations


## Flight Predictions
While a payload is in flight, SondeHub-Amateur will run a flight path prediction using the [Tawhiri prediction engine](https://github.com/projecthorus/tawhiri) at approximately 60-second intervals. To run a prediction, Tawhiri needs the following information:
* **Where is the payload?** - This is determined from the latest payload telemetry.
* **If the payload is on ascent:**
  * **What is the current ascent rate?** - This is determined by averaging the ascent rate of the payload over the last 60 seconds.
  * **What is the expected burst altitude?** - This is assumed to be 30km altitude, but can be customised (see below).
  * **What is the expected descent rate?** - This is assumed to be 5 m/s (as measured at sea-level), but can also be customised.
* **If the payload is on descent:**
  * **What is the expected descent rate?** - This is determined by averaging the current descent rate of the payload, and extrapolating it to sea level using an atmospheric density model, assuming a constant drag coefficient.

This covers a typical short (a few hours) flight. 

For flights that are expected to float, then if the payload is determined to be in float (greater than 2km altitude, and with an ascent or descent rate less than 0.5 m/s), then a float prediction will be run. This assumes a constant altitude, and predicts the path of the payload over the next 24 hours.

### Per-Callsign Prediction Parameters
**Per-callsign prediction parameters are coming soon!**

The prediction settings can be customised on a per-callsign basis by providing the following data:
* **Is the flight expected to float?**
* **What is the expected burst/float altitude?**
* **What is the expected descent rate?** (as measured at sea-level)

This information can be submitted on the SondeHub-Amateur Tracker site, under the 'Flight Information' tab.

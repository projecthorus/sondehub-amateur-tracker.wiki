## What's happened to HabHub / Habitat?
HabHub, the Habitat database, and associated utilities have been hosted on a server donated by [Nevis](https://www.nevis.co.uk/) (Anthony Stirk) since 2011. However, due to ongoing issues with server maintenance and rising power prices, continued hosting has become untenable. In early October, the server hosting HabHub/Habitat will be shut down. In addition to this, the software behind the Habitat servers has become extremely difficult to maintain, and a very large amount of work would be required to port it to a more modern operating system.

A huge thanks to Anthony for providing free hosting, and for the folks at Cambridge University SpaceFlight for developing a high-altitude balloon tracking system that has served us well for so many years!

## What is SondeHub?
[SondeHub](https://sondehub.org) started out in 2019 as a [database](https://github.com/projecthorus/sondehub-infra/wiki) and [mapping system](https://sondehub.org) for tracking meteorological radiosondes. It's hosted in Amazon Web Services, so it is scalable and reliable (though does cost more to run...). SondeHub is run by a small team lead by Michaela Wheeler and Mark Jessop, and is currently funded through [Patreon Sponsors](https://patreon.com/sondehub) and a grant from [Amateur Radio Digital Communications](https://www.ampr.org/). 

SondeHub has some similarities and difference to HabHub and Habitat. While the tracker might look the same (indeed, it is a fork of the [HabHub  Mobile Tracker](https://github.com/rossengeorgiev/habitat-mobile-tracker) written by Rossen Georgiev), the database behind it is somewhat different. There is currently no concept of flight or payload documents, at least not in the way that Habitat users might be familiar with. Instead, as long as telemetry is submitted in the [correct format](https://github.com/projecthorus/sondehub-infra/wiki/SondeHub-Telemetry-Format) then it is stored in the database and is displayable.

After running SondeHub with success for a few years, the team decided to have a go at adding support for storing and displaying Amateur Radio launches, using what we have learned from dealing with meteorological radiosonde telemetry. This became what is now [SondeHub-Amateur](https://amateur.sondehub.org).

## What is SondeHub-Amateur?
SondeHub-Amateur is what we hope will become the prime destination for tracking amateur high-altitude balloon launches. Currently we:
* Have a fully functional [tracker website](https://amateur.sondehub.org/), using Leaflet instead of Google Maps (no more 'for development used only' messages!)
* Automatically import balloon telemetry from the [APRS-IS network](https://github.com/projecthorus/sondehub-amateur-tracker/wiki/Getting-your-Flight-on-the-Sondehub-Amateur-Tracker#amateur-packet-reporting-system-aprs)
* Accept submitted data which meets our [telemetry format](https://github.com/projecthorus/sondehub-infra/wiki/%5BDRAFT%5D-Amateur-Balloon-Telemetry-Format) via an [open API](https://github.com/projecthorus/sondehub-infra/wiki/API-(Beta)#amateurtelemetry)
* Automatically run and display predictions for active flights using our instance of the [Tawhiri predictor].(https://github.com/projecthorus/tawhiri/)
* Have flight dashboards which allow for selecting, displaying and exporting telemetry.
* Have a version of the [HabHub predictor](https://predict.sondehub.org/), also using the Leaflet mapping system.
* Have a copy of the [Burst Calculator](https://sondehub.org/calc/) available.

What we currently *don't* have:
* Flight Documents, Payload Documents, and a UKHAS-format telemetry parser. Limited support for UKHAS-format telemetry is available through the [Horus-GUI](https://github.com/projecthorus/sondehub-amateur-tracker/wiki/Getting-your-Flight-on-the-Sondehub-Amateur-Tracker#rtty-using-ukhas-format-telemetry) telemetry decoder for RTTY transmissions, and Dave Akerman's [LoRa Utilities](https://github.com/projecthorus/sondehub-amateur-tracker/wiki/Getting-your-Flight-on-the-Sondehub-Amateur-Tracker#lora-ukhas-format-telemetry) for LoRa transmissions.
* An 'Hourly' Predictor (supplying predictions for the following week for particular launch sites). We hope to [add this functionality](https://github.com/projecthorus/leaflet_predictor/issues/3) to our predictor. 



* How to get telemetry on the map
* Current limitations
* Flight Documents (or lack thereof)
* Predictions
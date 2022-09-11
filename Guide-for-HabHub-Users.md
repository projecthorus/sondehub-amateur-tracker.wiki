## What's happened to HabHub / Habitat?
HabHub, the Habitat database, and associated utilities have been hosted on a server donated by [Nevis](https://www.nevis.co.uk/) (Anthony Stirk) since 2011. However, due to ongoing issues with server maintenance and rising power prices, continued hosting has become untenable. In early October, the server hosting HabHub/Habitat will be shut down. In addition to this, the software behind the Habitat servers has become extremely difficult to maintain, and a very large amount of work would be required to port it to a more modern operating system.

A huge thanks to Anthony for providing free hosting for all these years!

## What is SondeHub?
[SondeHub](https://sondehub.org) started out in 2019 as a [database](https://github.com/projecthorus/sondehub-infra/wiki) and [mapping system](https://sondehub.org) for tracking meteorological radiosondes. It's hosted in Amazon Web Services, so it is scalable and reliable (though does cost more to run...). SondeHub is run by a small team lead by Michaela Wheeler and Mark Jessop, and is currently funded through [Patreon Sponsors](https://patreon.com/sondehub) and a grant from [Amateur Radio Digital Communications](https://www.ampr.org/). 

SondeHub has some similarities and difference to HabHub and Habitat. While the tracker might look the same (indeed, it is a fork of the [HabHub  Mobile Tracker](https://github.com/rossengeorgiev/habitat-mobile-tracker) written by Rossen Georgiev), the database behind it is somewhat different. There is currently no concept of flight or payload documents, at least not in the way that Habitat users might be familiar with. Instead, as long as telemetry is submitted in the [correct format](https://github.com/projecthorus/sondehub-infra/wiki/SondeHub-Telemetry-Format) then it is stored in the database and is displayable.

After running SondeHub with success for a few years, the team decided to have a go at adding support for storing and displaying Amateur Radio launches, using what we have learned from dealing with meteorological radiosonde telemetry. This became what is now [SondeHub-Amateur](https://amateur.sondehub.org).

## What is SondeHub-Amateur?


TODO...

* How to get telemetry on the map
* Current limitations
* Flight Documents (or lack thereof)
* Predictions
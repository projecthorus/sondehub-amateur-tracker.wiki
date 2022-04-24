**The Sondehub-Amateur tracker is still under early development, so this documentation is still a work-in-progress!**

SondeHub-Amateur can display telemetry from a variety of different high-altitude balloon payloads. In most cases, you can determine what kind of telemetry the payload in question is using by looking at the 'Modulation' field, shown in the payload detail area. Information on how to receive some of the more common modulation types is provided below.

## Horus Binary (v1/v2)
TODO - Horus-GUI / horusdemodlib

## RTTY / LoRa (UKHAS Strings)
Currently support for RTTY telemetry in SondeHub-Amateur is extremely limited, as there is currently no UKHAS-compliant string parser in the telemetry processing pipeline.

Limited support for receiving and uploading RTTY is available through the use of Horus-GUI, which will decode some RTTY transmissions. 

## APRS
APRS telemetry is received by APRS 


## WSPR
TODO


## LoRaWAN (TTN v3 / Helium)
TODO - TTNHABBridge
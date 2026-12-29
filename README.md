# melb.now

**A free live 3D map of Melbourne's trams, trains and buses: [melb.now](https://melb.now)**

It shows where Melbourne's trams, metropolitan trains, V/Line trains and buses are right now, moving through a 3D model of the city. It runs in the browser on phones and computers. There is no app to install and nothing to sign up for.

[![A Melbourne E-class tram on route 96 in Spencer Street, followed live on melb.now](images/tram-96.jpg)](https://melb.now/tram/96)

## What you can do

- **Find your tram, train or bus.** Search for a route, stop or station, or open a route directly, and see its vehicles on the map.
- **Ride along.** Follow a vehicle from behind, ahead, the kerb or above, or sit in the driver's cab.
- **Walk around.** Step off at any point and explore the streets on foot.
- **See what is due.** Open a stop or station for the next services.
- **Change the light.** Drag the clock to see the city at another time of day. By default the sun, shadows and weather match what is outside.
- **Play a whole day.** Watch every service in the day's timetable run in about a minute at [melb.now/day](https://melb.now/day).

## Go straight to a route

| | Address | Example |
|---|---|---|
| Trams (24 routes) | `melb.now/tram/{number}` | [melb.now/tram/96](https://melb.now/tram/96) |
| Metropolitan trains (16 lines) | `melb.now/train/{line}` | [melb.now/train/frankston](https://melb.now/train/frankston) |
| V/Line trains (13 lines) | `melb.now/vline/{line}` | [all V/Line lines](https://melb.now/vline) |
| Buses (474 routes) | `melb.now/bus/{number}` | [melb.now/bus/901](https://melb.now/bus/901) |
| Train stations (320) | `melb.now/station/{name}` | [melb.now/station/flinders-street](https://melb.now/station/flinders-street) |

## The city

More than 200 landmarks are modelled one by one, along with 18 types of tram and train.

| | |
|---|---|
| ![Luna Park and the Palais Theatre in St Kilda, in 3D](images/luna-park.jpg) | ![A Glen Waverley train leaving Southern Cross Station](images/southern-cross-station.jpg) |
| ![Flinders Street Station from above, with trains at the platforms](images/flinders-street-station.jpg) | ![The Melbourne Cricket Ground and Yarra Park](images/mcg.jpg) |
| ![The Royal Exhibition Building in Carlton](images/royal-exhibition-building.jpg) | ![The West Gate Bridge over the Yarra](images/west-gate-bridge.jpg) |

## How is it different from tramTRACKER?

tramTRACKER is Yarra Trams' official service and answers "when is the next tram at my stop?". melb.now is an independent map and answers "where is my tram now?". It also covers trains, V/Line and buses. Its tram arrival times come from tramTRACKER, so if the two disagree about a tram, trust tramTRACKER.

## How live is it?

A position is usually 20 seconds to 2 minutes old when it arrives. The map then carries the vehicle along its route at the speed worked out from its last few reports, and corrects itself when the next one comes in. A vehicle that has sent nothing for five minutes is not drawn.

## Data

- **Live positions:** Transport Victoria open data (GTFS Realtime), and tramTRACKER for trams
- **Timetable, routes and stops:** Transport Victoria, checked every week
- **Streets and tracks:** © OpenStreetMap contributors
- **City buildings and trees:** City of Melbourne open data
- **Suburban trees and property boundaries:** Vicmap
- **Terrain:** Geoscience Australia and Vicmap
- **Weather:** Open-Meteo
- **Aircraft:** adsb.fi

## How it is made

TypeScript with no framework. MapLibre GL JS handles the camera and base map; the city, vehicles and light are custom WebGL 2 layers. Landmarks and vehicles are written as code, so there are no model files to download. Most of the code was written with AI coding tools.

I started making it while visiting Melbourne, because I couldn't find a tram and train tracker I liked. It grew into a way to keep the city with me after I leave.

## About this repository

This page is an introduction. The source code is not public. If something on the map looks wrong, or your stop is missing, please [open an issue](../../issues).

melb.now is unofficial. It is not run by, or connected with, Transport Victoria, Yarra Trams, Metro Trains or V/Line.

## 中文

melb.now 是一张免费的墨尔本实时 3D 公交地图，可以看到电车、火车、V/Line 和巴士此刻开到了哪里。用浏览器打开就行，不用装 App，也不用注册。中文版：[melb.now/zh](https://melb.now/zh)

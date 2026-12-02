---
layout: post
title: "Elude: Drive Unseen"
description: "Driving directions that avoid automated license plate readers."
tags: [typescript react maps privacy open-source]
comments: false
---

In September I released [Elude](https://eludeapp.com), an open source web app that gives you driving directions around automated license plate readers (ALPRs). You give it a start and a destination, and it looks for a route that doesn't pass any known cameras. The code is on [GitHub](https://github.com/lopro-labs/elude) under the MIT license.

## Five Cameras or None

Here is a drive across Atlanta, from the Georgia Aquarium to Piedmont Park. This is the fastest route:

![Elude showing the fastest route, 8 minutes and 3.6 miles, passing 5 cameras](/images/elude/fastest-route.jpg)

It's 8 minutes, 3.6 miles, and 5 cameras. This is the camera-free route:

![Elude showing the camera-free route, 8 minutes and 3.9 miles, passing no cameras](/images/elude/zero-camera-route.jpg)

It's 3.9 miles with no known cameras, and it adds less than a minute. Not every trip works out that well. Some detours are long, and sometimes there is no camera-free route at all. In that case Elude returns the route that passes the fewest. The fastest route is always shown next to it, so you can decide whether the detour is worth it.

## How It Works

The camera locations come from OpenStreetMap, the same crowdsourced data behind [DeFlock](https://deflock.org). The API refreshes them every six hours, and as I write this it's tracking about 135,000 of them.

Each camera near the trip gets a small buffer drawn around it, 30 meters by default. Then three requests go to [GraphHopper](https://www.graphhopper.com) in parallel:

- **Strict** blocks the buffered roads.
- **Soft** penalizes them heavily, so a camera is only crossed when necessary.
- **Fastest** ignores cameras and serves as the baseline.

If strict finds a path, it wins. Otherwise soft is the fallback.

The details were the interesting part. Many cameras only face one direction, so when the map data includes a facing, driving behind one doesn't count. A flat circle also can't tell an overpass from the street below it, so bridges and tunnels are penalized instead of blocked, and those crossings are flagged as possibly not visible.

Speed took some work too. Remembering the camera geometry and only considering areas along the route's corridor cut the cost of an avoidance route by roughly 6x.

## On the Road

![Elude on a phone: a camera ahead alert, a passing camera alert, and the trip log](/images/elude/mobile-alerts.jpg)

Elude has turn-by-turn navigation with voice, and it installs on a phone as a PWA. It warns you about 300 meters before each mapped camera and again as you pass it. If you don't need directions, Scout mode gives you the same alerts while you just drive.

## The Trip Log

![The Elude trip log listing the time and manufacturer of each camera passed](/images/elude/trip-log.jpg)

The cameras you pass are kept in a log in your browser. From there you can export a CSV, or get a public records request for each operator that cites the state's statute and response deadline. Trip logs never leave your device, and the API scrubs coordinates from its own logs.

(These screenshots come from the launch demo. Since then "Watch" has become "Scout", "Simulate" has become "Preview", and previews are no longer saved to the trip log.)

## The Stack

The front end is React and MapLibre GL, the API is Node and Fastify, and GraphHopper does the routing. It all runs in Docker. The whole contiguous US can be served from a 24 GB box using a memory-mapped graph, or you can run just your own state on something much smaller.

## The Fine Print

Elude only knows about cameras somebody has mapped. Zero cameras means zero *known* cameras. It's a privacy and awareness tool, it doesn't interfere with any camera, and you still have to obey traffic laws.

If you know of a camera that's missing, add it to [OpenStreetMap](https://www.openstreetmap.org) and every project using that data benefits. [Try it out](https://eludeapp.com), and if something's broken, [open an issue](https://github.com/lopro-labs/elude/issues).

<small>Map data © OpenStreetMap contributors. Map tiles by OpenFreeMap / OpenMapTiles.</small>

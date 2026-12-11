---
title: SL's APIs
layout: "single"
weight: 2
image: '/media/2024/09/banner_pendeltag.jpg'
image_position: 'bottom'
aliases:
  - ../our-apis/sl/
cascade:
  - image: '/media/2024/09/banner_pendeltag.jpg'
  - image_position: 'bottom'
---

SL's APIs is a collection of 3 APIs which provide information about planned and realtime traffic.

| Well suited for                                 | Not so suited for                                |
|:------------------------------------------------|:-------------------------------------------------|
| Quickly getting the next departures from a stop | Analysing public transport information           |
| Quickly calculating a route from A to B         | Applications requiring huge amounts of API calls |
| Digital Signage                                 | Data visualisation                               |
| Mobile applications                             | Building your own route-planner algorithm        |
| Websites                                        |                                                  |

{{% info %}} SL's APIs only offer data for SL's traffic. The [Trafiklab Realtime APIs](/api/our-apis/trafiklab-realtime-apis/)
offer departures and arrivals, and [ResRobot](/api/our-apis/resrobot-v21/) offers route planning, for entire Sweden.
{{% /info %}}

{{% info %}} If you want to do analytics, or if your service will have more than a million active users, we
recommend using GTFS data directly, or hosting your own API based on GTFS data. {{% /info %}}

{{% page-ref "/api/our-apis/trafiklab-realtime-apis/" "/api/our-apis/resrobot-v21/" "/api/gtfs-datasets/gtfs-regional/" %}}

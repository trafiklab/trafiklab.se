---
title: Departure boards
description: We'll discuss which data-sources you need for departure boards
---

A departure board contains simple yet extremely useful public transport data. Departure and arrival board APIs return
departures and arrivals for a stations based on its id. This means that showing a departure board consists of two parts:
finding the station id, and fetching the data.

### For apps and small websites
 
If you simply want to show the next departures on a digital signage board in shopping mall, on a smartphone, smartwatch,
smart mirror or similar, you can make use of [the Trafiklab Realtime APIs](/api/our-apis/trafiklab-realtime-apis/_index.md).
These APIs provide an easy way to fetch the departures or arrivals at any stop, either now or in the future, including
realtime data, cancellations and platforms.

#### Finding the id of a stop

In order to specify which station you want data from, you will need to obtain the id for that station. You can search
for stops by name using the [Trafiklab Stop Lookup API](/api/our-apis/trafiklab-realtime-apis/stop-lookup.md). Follow
the link below to read about the other methods to obtain the id of a stop.

{{% page-ref page="obtaining-stop-ids" %}}

#### Getting the departures or arrivals

The departures or arrivals for the chosen id can be obtained by a single request to
our [Trafiklab Timetables API](/api/our-apis/trafiklab-realtime-apis/timetables.md).
Read the API documentation for more information about the parameters and response format.

### For large websites and analytics

Larger websites or apps that need to handle a lot of traffic, it might be easier to create your own, local API. This can
be done either through a self-hosted [OpenTripPlanner](https://github.com/opentripplanner) instance, fed
with [GTFS Sweden 3](/api/gtfs-datasets/gtfs-sweden/)
or [GTFS Regional](/api/gtfs-datasets/gtfs-regional/) data, or by creating your own
wrapper around our GTFS data.

Upgrading version may be exercised as step-by-step updating individual dependencies.

## Upgrading Turf from v0.3.0 to v0.5.0

* `CoordinateBounds` class was replaced by `Turf.BoundingBox`.
* `Polyline` is replaced with `Turf.LineString`.
* Review existing `Polyline.closestCoordinate(to:` and other `LineString.IndexedCoordinate` usage as it's `.distance` property now reflects it's description. Previously, `Polyline.closestCoordinate(to:` showed distance between provided coordinate and the closest `Polyline` point. Now, it shows distance from `Polyline`'s first point, as stated in the doc.

## Upgrading MapboxDirections from v0.31.0 to v0.33.0

<being appended>

## Upgrading MapboxNavigation from v0.40.0 to v1.0.00

<being appended>
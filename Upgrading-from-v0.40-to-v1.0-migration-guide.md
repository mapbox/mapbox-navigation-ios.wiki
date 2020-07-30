Upgrading version may be exercised as step-by-step updating individual dependencies.

## Upgrading Turf from v0.3.0 to v0.5.0

* `CoordinateBounds` class was replaced by `Turf.BoundingBox`.
* `Polyline` is replaced with `Turf.LineString`.
* Review existing `Polyline.closestCoordinate(to:` and other `LineString.IndexedCoordinate` usage as it's `.distance` property now reflects it's description. Previously, `Polyline.closestCoordinate(to:` showed distance between provided coordinate and the closest `Polyline` point. Now, it shows distance from `Polyline`'s first point, as stated in the doc.

## Upgrading MapboxDirections from v0.31.0 to v0.33.0

Number of entities was renamed or replaced:
* `Tracepoint.alternateCount` renamed to `Tracepoint.countOfAlternatives`.
* `MBDefaultWalkingSpeed` replaced by `CLLocationSpeed.normalWalking`
* `MBMinimumWalkingSpeed` replaced by `CLLocationSpeed.minimumWalking`
* `MBMaximumWalkingSpeed` replaced by `CLLocationSpeed.maximumWalking`
* `Route.coordinates` replaced by `Route.shape`
* `RouteStep.coordinates` replaced by `RouteStep.shape`
* `Route.coordinateCount` and `RouteStep.coordinateCount` properties have been removed, use `LineString.coordinates` instead.

Other changes:
* `TransportType.none`, `ManeuverType.none`, and `ManeuverDirection.none` are removed. To handle those cases, add `catch`ing decoding error.
* Removed the `Lane` class in favor of storing an array of `LaneIndications` directly in the `Intersection.approachLanes property`.
* Removed the `ComponentRepresentable` protocol, `VisualInstructionComponent` class, and `LaneIndicationComponent` class in favor of a VisualInstruction.Component enumeration that contains a VisualInstruction.Component.TextRepresentation and/or VisualInstruction.Component.ImageRepresentation, depending on the type of component.
* The `RouteCompletionHandler` and `MatchCompletionHandler` closures’ `error` argument is now a `DirectionsError` instead of an `NSError`. Update callbacks accordingly.
* Classes such as `Route`, `Match`, and `RouteStep` conform to the Codable protocol. If you had you own implementation - remove it.

## Upgrading MapboxNavigation from v0.40.0 to v1.0.00

<being appended>
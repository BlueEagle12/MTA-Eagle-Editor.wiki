# Custom GTA:SA traffic lights

GTA:SA splits a traffic light into two independent systems:

1. The visible lamp is a stock-model special case.
2. Traffic AI stops because the nearby car-path link is marked as a
   north/south or east/west traffic-light link.

Adding a red, yellow, and green texture to an ordinary custom object does not
make either system work.

## Native visual requirements

`CTrafficLights::DisplayActualLight` is called only for GTA's hard-coded traffic
light model IDs. The function scans type-0 light entries in the model's 2DFX
section and classifies them by RGB:

- red: red is greater than 200 and green is 100 or less
- yellow/orange: red is greater than 200 and green is greater than 100
- green: every other traffic-signal light color

The light's local Y sign identifies the visible side of the model. A one-sided
signal should put all three effects just in front of its lenses on the same
side of local Y.

The stock cycle is about 33 seconds:

- north/south: green 10 s, yellow 2 s, red for the remainder
- east/west: red 12 s, green 10 s, yellow 2 s, red for the remainder

MTA's `setTrafficLightState` can replace or lock that global cycle.

## Eagle authoring workflow

1. Open the DFF Editor, select the face at the center of a bulb, then use
   **Add Corona Preset** to add the matching **Traffic Light — Red**,
   **Traffic Light — Amber**, or **Traffic Light — Green** effect.
2. The preset fills in `coronastar`, range `18`, corona size `1`, traffic show
   mode `7`, reflection, shadow, timing, height-update, and view-direction
   values from GTA's stock traffic lights.
3. Place each effect at the center of its matching lens.
4. When exactly one writable definition uses the edited DFF, Eagle assigns
   **Native Behavior Model** `1352` (`CJ_TRAFFIC_LIGHT3`) automatically.
   Otherwise, set that field manually on the intended definition.
5. Save and reload the map resource.

The definition written by Eagle looks like:

```xml
<definition
    id="my_traffic_light"
    dff="my_traffic_light"
    txd="my_traffic_light"
    col="my_traffic_light"
    nativeModel="1352"
    physicsRoot="1352"
    simulated="true"
/>
```

`nativeModel` and `physicsRoot` have different jobs:

- `nativeModel="1352"` uses the real stock model slot, which is necessary for
  GTA's hard-coded traffic-light rendering branch.
- `physicsRoot="1352"` copies the physical-properties group used for breakable
  traffic-light behavior. It does not enable the light cycle by itself.

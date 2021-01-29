## Counting time in Bluesky
In Bluesky, the counting time is a property of the detector, so its default plans (plan = scan) don't even have a *time* option. Our **local plans** do have a `monitor` option which allows for inputing the time in the scan. See the [detectors page](https://github.com/APS-4ID-POLAR/ipython-polar/wiki/Usage-examples:-Detectors) for details on how to change their counting times.

## Bluesky pre-assembled plans
Bluesky has a nice set of pre-assembled [plans](https://blueskyproject.io/bluesky/plans.html), which are loaded during startup, and are placed under `bp` [for instance, the `rel_scan` plan can be called as `bp.rel_scan(...)`]. The doctoring of each plan has information on the required and optional parameters (to access it you can add a question mark to the function, for instance `bp.rel_scan?`), but most will be called as (using `rel_scan` as an example):
```
RE(bp.rel_scan([detectors], positioner, start, end, number_of_points))
```
where `[detectors]` is a list containing all detector to be triggered, for instance `[scalerd]` and positioner can be any movable object (like a motor or temperature).

## Local plans
We have setup four plans [`lup`, `ascan`, `Escan`, and `qxscan`] that are meant to be more similar to SPEC, and that are designed to handle options to do dichroic scans, stage and unstage the 6T magnet, and change counting times. **These functions still needs improvements**. All of them have the `dichro` and `lockin` boolean flags that manage dichroic scans. **But to run those scans you first need to setup the phase retarders typing `pr_setup.config()` and following the prompts.** (using the `fourc.x` motor as an example)

### lup - relative scan
```
RE(lup(fourc.x, -100, 100, monitor=None, detectors=[scalerd], lockin=False, dichro=False, **kwargs))
```
A number can be passed to `monitor`, which will change the monitor counts. If `monitor=None` it will default to the current settings in the detectors.

**Note that keyword arguments do not need to be typed in if default is used.** For example, this same scan can be run as:
```
RE(lup(fourc.x, -100, 100))
# If lockin scan:
RE(lup(fourc.x, -100, 100, lockin=True))
```

### ascan - absolute scan
```
RE(ascan(fourc.x, -100, 100, monitor=None, detectors=[scalerd], lockin=False, dichro=False, **kwargs)
```
Same options as `lup`

### Escan - energy scan with constant energy interval
```
RE(Escan(detectors, energy_0, energy_f, steps, md=None, dichro=False, lockin=False))
```
Here you have to input the `detectors`, which must be a list (for instance `detectors=[scalerd]`). It is recommended that `energy_0 > energy_f` to avoid the undulator backlash.

### qxscan - energy scan with constant q intervals
This requires to first run `qxscan_setup.setup()` which will guide you through the setup. Note that it has the `qxscan_setup.save_params_json()` and `.load_params_json()` to store and retrieve configurations.

```
qxscan_setup.setup()
... # go through prompts
# runs qxscan with these parameters
RE(qxscan(detectors, edge_energy, md=None, dichro=False, lockin=False))
qxscan_setup.save_params_json('First_scan.json') # saves parameters to a text file
qxscan_setup.load_params_json('Params_for_second_scan.json') # loads parameters file
# runs qxscan with new parameters from 'Params_for_second_scan.json'
RE(qxscan(detectors, edge_energy, md=None, dichro=False, lockin=False))
```
`qxscan_setup.setup()` will create a list of relative energy positions. `edge_energy` is the reference energy (normally the absorption edge). 
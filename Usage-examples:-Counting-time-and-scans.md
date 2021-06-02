## Counting time in Bluesky
In Bluesky, the counting time is a property of the detector, so its default plans (plan = scan) don't even have a *time* option. Our **local plans** do have a `time` option which allows for inputing the time in the scan. See the [detectors page](https://github.com/APS-4ID-POLAR/ipython-polar/wiki/Usage-examples:-Detectors) for details on how to change their counting times.

## `counters`

The _standard_ Bluesky plans require passing the detectors as an argument. To mimic SPEC, we created a `counters` object that is used to manage the detectors, which then do not need to be passed to our _local plans_. Usage:

```python
# Selects IC4 as detector and doesn't change monitor:
counters('Ion Ch 4')
# Changes monitor to 'Ion Ch 3':
counters('Ion Ch 4', 'Ion Ch 3')
# Changes detector to 'Ion Ch 2', monitor to 'Time', and change monitor preset:
counters('Ion Ch 2', 'Time', 2) # 2 sec/point
# Changes detector to 'Ion Ch 3', monitor to 'Ion Ch 1', and change monitor preset:
counters('Ion Ch 3', 'Ion Ch 1', 1000) # 1000 Ion Ch 1 counts/point
# Both 'Ion Ch 5' and 'Ion Ch 4' as detectors, and 'Ion Ch 3' as monitor:
counters(['Ion Ch 4', 'Ion Ch 5'], 'Ion Ch 3')
# Vortex as detector, it can only be used with "Time" as a monitor:
vortex = load_vortex('xspress', 4)
counters(vortex)
# But you can mix scaler and other detectors:
counters([vortex, 'Ion Ch 5'])
```

Every device can be used as a detector during a scan. The `counters` class handles it through `counters.extra_devices`:

```python
# Collect lakeshore 340 sample temperature at every point:
counters.extra_devices = lakeshore340.sample
# For multiple devices are entered:
counters.extra_devices = [lakeshore340.sample, kepko.current]
# or:
counters.extra_devices = lakeshore340.sample
counters.extra_devices += [kepko.current]
```

## Local plans
We have setup four plans [`lup`, `ascan`, and `qxscan`] that are meant to be similar to SPEC, and that are designed to handle options to do dichroic scans, stage and unstage the 6T magnet, and change counting times. **These functions still needs improvements**. All of them have the `dichro` and `lockin` boolean flags that manage dichroic scans. **But to run those scans you first need to setup the phase retarders typing `pr_setup()` and following the prompts.** Note that all positioners can be scanned using `lup` or `ascan`, this includes not only motors, but temperature, energy or magnetic field. The `qxscan` is the only type of scan that is only for the beamline energy.

The following will use the `fourc.x` motor as an example of positioner.

### lup - relative scan
```python
RE(lup(fourc.x, -100, 100, time=None, detectors=None, lockin=False, dichro=False, **kwargs))
```

A number can be passed to `time`, which will change the monitor counts that was setup in `counters`. If `time=None` it will default to the current settings in the detectors.

**Note that keyword arguments do not need to be typed in if default is used.** For example, this same scan can be run as:
```python
RE(lup(fourc.x, -100, 100))
# If lockin scan:
RE(lup(fourc.x, -100, 100, lockin=True))
```

### ascan - absolute scan
```python
RE(ascan(fourc.x, -100, 100, time=None, detectors=None, lockin=False, dichro=False, **kwargs)
```
Same options as `lup`

### qxscan - energy scan with constant q intervals
This requires to first run `qxscan_setup.setup()` which will guide you through the setup. Note that it has the `qxscan_setup.save_params_json()` and `.load_params_json()` to store and retrieve configurations.

```python
qxscan_setup()
... # go through prompts
# runs qxscan with these parameters
RE(qxscan(edge_energy, time=None, detectors=None, lockin=False, dichro=False, **kwargs))
qxscan_setup.save_params_json('First_scan.json') # saves parameters to a text file
qxscan_setup.load_params_json('Params_for_second_scan.json') # loads parameters file
# runs qxscan with new parameters from 'Params_for_second_scan.json'
RE(qxscan(edge_energy))
```
`qxscan_setup()` will create a list of relative energy positions. `edge_energy` is the reference energy (normally the absorption edge).

## Bluesky pre-assembled plans
Bluesky has a nice set of pre-assembled [plans](https://blueskyproject.io/bluesky/plans.html), which are loaded during startup, and are placed under `bp` [for instance, the `rel_scan` plan can be called as `bp.rel_scan(...)`]. The doctoring of each plan has information on the required and optional parameters (to access it you can add a question mark to the function, for instance `bp.rel_scan?`), but most will be called as (using `rel_scan` as an example):
```python
RE(bp.rel_scan([detectors], positioner, start, end, number_of_points))
```
where `[detectors]` is a list containing all detector to be triggered, for instance `[scalerd]` and positioner can be any movable object (like a motor or temperature). 
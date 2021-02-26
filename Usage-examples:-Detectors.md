# scalerd
This device is the scaler channel in the D hutch. Any channel can be used as a `monitor`, with the default being "Time".
```python
scalerd.select_monitor('Time') # Selects time as the monitor
scalerd.preset_monitor.put(1) # Will count 1 second per point
scalerd.select_plot_channels(['Ion Ch 2']) # Will plot ion chamber 2

scalerd.select_monitor('Ion Ch 4') # Selects ion chamber 4 as monitor
scalerd.preset_monitor.put(100000) # Gate is now 100000 counts in IC4
scalerd.select_plot_channels(['Ion Ch 5']) # Will plot ion chamber 5
```

# vortex

### Loading
The vortex is not automaSince we often don't have it connected at the beamline, it will not load on startup, you have to do:
```python
vortex = load_vortex('xspress', 4)
```
where the first argument is the electronics used (only xspress so far), and the second the number of channels (1 or 4 here).

### Organization and useful functions/signals
The detector is organized per channel, which then contains its ROIs. Each ROI has a its `.total_rbv` `Signal` that has the counts for that channel + ROI. Note that we can use as many ROIs as we want, but the `load_vortex` function enables only 2 during startup. Each channel/ROI has functions to change the ROI ranges, but the easiest would be to use these (see docstrings for more details):
```python
vortex.set_roi(index, ev_low, ev_size, name='', channels=None)
vortex.enable_roi(self, index, channels=None)
vortex.disable_roi(self, index, channels=None)
```
The `vortex.corrected_counts.roi01 .roi02 ...` has the total corrected counts per enabled ROI. One difficulty here is that we can enable/disable individually, but `corrected_counts` ROI will only be enabled if a given ROI is enabled in all channels, and you must run `.set_roi`, `.enable_roi` or `.disable_roi`. For example:
```python
# This will enable ROI1 for all channels, but ROI2 only for channel 1, so 
# vortex.corrected_counts.roi02 is disabled!
vortex.enable_roi(1)
vortex.disable_roi(2)
vortex.Ch1.rois.roi02.enable()

# This will enable ROI2 in all channels, but 
# vortex.corrected_counts.roi02 is still disabled!
for i in range(1, 5):
    getattr(vortex, f'Ch{i}').rois.roi02.enable()
```

**NOTE**: all SCA parameters of all channels plus all ROI raw counts of enabled ROIs will always be read (they are all marked as Kind.normal), but only the enabled ROIs in `vortex.corrected_counts` will be plotted. So, in the first example above, the `vortex.corrected_counts.roi02` is disabled, but `vortex.Ch1.rois.roi02.total_rbv` will still be read.ically loaded at the beamline (because we often have it disconnected).

# counters

The `counters` class was created in order to facilitate the handling and control over the detectors and monitor. The `detectors` stored here are passed to the local scans when the detectors are not specified in the scan call.

```python
# This selects the "Ion Ch 4" as detector, and "Time" as monitor:
counters('Ion Ch 4')
RE(lup(mag6t.tabx, -1, 1, 50, 1))  # Scan with Ion Ch 4 as detector, and 1 sec/point
# Changes monitor to 'Ion Ch 3':
counters('Ion Ch 4', 'Ion Ch 3')
RE(lup(mag6t.tabx, -1, 1, 50, -1000))  # Scan with Ion Ch 4 as detector, and 1000 Ion Ch 3 counts/point
```

The detectors can be a list, and if a detector that is not a scaler channel is used, then you must enter the python instance:
```python
# Both 'Ion Ch 5' and 'Ion Ch 4' as detectors, and 'Ion Ch 3' as monitor:
counters(['Ion Ch 4', 'Ion Ch 5'], 'Ion Ch 3')
# Vortex as detector. Note that this will automatically set 'Time'
# as the monitor, regardless of what is entered:
vortex = load_vortex('xspress', 4)
counters(vortex)
# This will still use 'Time' as monitor:
counters(vortex, 'Ion Ch 3')
# But you can mix scaler and other detectors:
counters([vortex, 'Ion Ch 5'])
```

All beamline devices are read before and after the scan in the "baseline" stream. But the `counters` also has the `extra_devices` attribute, which is a list of other devices that you want to read during the scan (at every point), but not plot:

```python
# Both 'Ion Ch 5' and 'Ion Ch 4' as detectors, and 'Ion Ch 3' as monitor:
counters(['Ion Ch 4', 'Ion Ch 5'], 'Ion Ch 3')
# Also read the 6T magnet sample temperature for every scan point:
counters.extra_devices = lakeshore_336.loop2
# Read both 6T magnet sample temperature and the magnet table x position:
counters.extra_devices = [lakeshore_336.loop2, mag6t.tabx]
```

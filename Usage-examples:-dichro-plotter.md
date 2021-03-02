Start plot:

```python
model, view = start_plot_dichro(monitor='Ion Ch 4', detector='Ion Ch 5', fluo=True)
```

The goal is for `monitor` and `detector` kwargs to be useless. The dichro plotter will only run when a the `hints` metadata has a `"scan_type": "dichro"` entry. Then it will also read the `monitor` and `detectors` hints.

`fluo` determines if a fluorescence scan will be plot (fluo = True, then XAS = I/I0) or transmission (fluo = False, then XAS = ln(I0/I)). It can set during startup (as above), or anytime after with:
```python
model.fluo = False
# or
model.fluo = True
```

By default, the plotter will generate a new tab for every new 'x' positioner. If you want to force new tabs for all positioners:
```python
model.new_plot()
```

or only for one particular positioner ('magnet_6T_tabx' in this example):
```python
model.new_plot('magnet_6T_tabx' )
```

if the window is closed, you can reopen it with:
```python
view.show()
```


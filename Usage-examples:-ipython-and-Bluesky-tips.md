# ipython

### Magics
ipython has a set of convenient default ["magics" commands](https://ipython.readthedocs.io/en/stable/interactive/magics.html). Some of the most useful ones involve loading external files, which can be used in a similar way as to the SPEC macros:
#### `%load`
It will load the file into ipython as if you typed it. It can be useful so that you can modify the contents, but it can get more annoying if the file is long. Since it is loading the text into ipython, you can use the same functions that were already imported into ipython.
```python
In [1]: import numpy as np
In [2]: %load example.py
In [3]: # %load example.py
   ...: print(np.sqrt(4))
   ...: 
2.0
```
#### `%run`
Similar to `%load`, but just runs the content of the file. One important difference is that the file to be ran needs to have self-consistent imports. If we try to run the "example.py" file from above:
```python
In [4] %run example.py
---------------------------------------------------------------------------
NameError                                 Traceback (most recent call last)
~/Desktop/example.py in <module>
----> 1 print(np.sqrt(4))
      2 

NameError: name 'np' is not defined
```
We need to import `numpy` within "example.py", then:
```python
In [4] %run example.py
2.0
```
**Note**: both `%load` and `%run` can also be used to define functions!

### Docstring
Functions and classes can be described using docstring, which are easily accessible within ipython by adding a ? to the end of the function. For example, at 4-ID-D, we have a function called `moveE`:
```python
In [1]: moveE?
Signature: moveE(energy, undscan=False, group=None)
Docstring:
Move beamline energy.

It reads the tracking flags of the undulator and phase retarders.

Parameters
----------
energy : float
    Target energy
undscan : boolean, optional
    If True, it moves only the undulator energy
group : string, optional
    Used to mark these as a unit to be waited on.

See Also
--------
:func:`bluesky.plan_stubs.mv`
:func:`undscan`
:func:`Escan`
File:      ~/.ipython/profile_bluesky/startup/instrument/plans/energy_plans.py
Type:      function
```

# Bluesky

Bluesky has some helpful default functions:

#### `.summary()`
Available for all devices, display a summary of the device component:
```python
In [1]: xbpm.summary()
data keys (* hints)
-------------------
*XBPM_x
 XBPM_x_user_setpoint
*XBPM_y
 XBPM_y_user_setpoint

read attrs
----------
y                    EpicsMotor          ('XBPM_y')
y.user_readback      EpicsSignalRO       ('XBPM_y')
y.user_setpoint      EpicsSignal         ('XBPM_y_user_setpoint')
x                    EpicsMotor          ('XBPM_x')
x.user_readback      EpicsSignalRO       ('XBPM_x')
x.user_setpoint      EpicsSignal         ('XBPM_x_user_setpoint')

config keys
-----------
XBPM_x_acceleration
XBPM_x_motor_egu
XBPM_x_user_offset
XBPM_x_user_offset_dir
XBPM_x_velocity
XBPM_y_acceleration
XBPM_y_motor_egu
XBPM_y_user_offset
XBPM_y_user_offset_dir
XBPM_y_velocity

configuration attrs
-------------------
y                    EpicsMotor          ('XBPM_y')
y.user_offset        EpicsSignal         ('XBPM_y_user_offset')
y.user_offset_dir    EpicsSignal         ('XBPM_y_user_offset_dir')
y.velocity           EpicsSignal         ('XBPM_y_velocity')
y.acceleration       EpicsSignal         ('XBPM_y_acceleration')
y.motor_egu          EpicsSignal         ('XBPM_y_motor_egu')
x                    EpicsMotor          ('XBPM_x')
x.user_offset        EpicsSignal         ('XBPM_x_user_offset')
x.user_offset_dir    EpicsSignal         ('XBPM_x_user_offset_dir')
x.velocity           EpicsSignal         ('XBPM_x_velocity')
x.acceleration       EpicsSignal         ('XBPM_x_acceleration')
x.motor_egu          EpicsSignal         ('XBPM_x_motor_egu')

unused attrs
------------
```

#### `wa`
Similar to the SPEC `wa`, but shows all devices (not only motors). It also allows for printing only certain `labels`, for example:
```python
In [1]: wa lakeshore
lakeshore
  Positioner                     Value       Low Limit   High Limit  Offset     
  lakeshore 336_loop1            300.395     0.0         0.0         AttributeError
  lakeshore 336_loop2            0.0         0.0         0.0         AttributeError
  lakeshore340ht_control         0.0         0.0         0.0         AttributeError
  lakeshore340ht_sample          0.0         0.0         0.0         AttributeError
  lakeshore340lt_control         0.0         0.0         0.0         AttributeError
  lakeshore340lt_sample          0.0         0.0         0.0         AttributeError

  Local variable name                    Ophyd name (to be recorded as metadata)
  lakeshore_336                          lakeshore 336                         
  lakeshore_340ht                        lakeshore340ht                        
  lakeshore_340lt                        lakeshore340lt

In [2]: wa detectors
detectors
  Local variable name                    Ophyd name (to be recorded as metadata)
  apd_parameters                         apd                                   
  scalerb                                scalerb                               
  scalerd                                scalerd                               
```


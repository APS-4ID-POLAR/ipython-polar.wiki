### Source

| Device | Component          | Description            |
| :----: | :----------------: | :--------------------- |
|  aps   |  -                 | APS machine parameters |
|   -    |  lifetime          |  |
|   -    |  aps_cycle         |  |
|   -    |  machine_status    |  |
|   -    |  operating_mode    |  |
|   -    |  shutter_permit    |  |
|   -    |  fill_number       |  |
|   -    |  orbit_correction  |  |
|   -    |  global_feedback   |  |
|   -    |  global_feedback_h |  |
|   -    |  global_feedback_v |  |
|   -    |  operator_messages |  |
| undulator | - | 4-ID-D undulator. All energies in keV. |
| - | energy | |
| - | deadband | |
| - | backlash | |
| - | offset | Energy offset to the monochromator. |
| - | tracking | Boolean flag to control energy tracking.|

### Monochromator

| Device | Component          | Description            |
| :----: | :----------------: | :--------------------- |
|  mono  |  -                 | Kohzu monochromator. All energies in keV.|
|   -    |  energy |  |
|   -    |  x2 |  |
|   -    |  y2 |  |
|   -    |  z2 |  |
|   -    |  thf2 |  |
|   -    |  chi2 |  |
|   -    |  tablex |  |
|   -    |  tabley |  |

### Phase Retarders

| Device        | Component | Sub-Component | Description |
| :-----------: | :-------: | :-----------: | :---------- |
|  pr1, pr2, or pr3  | - | - | PR1, PR2 and PR3 phase retarders.|
|      -        | th | - | PR theta motor - connected to `.energy`, moving `.th` updates `.energy`.|
|      -        | energy | - | Energy *pseudo* motor - connected to `.th`, changing `.energy` moves `.th` |
|      -        | x | - | x motor |
|      -        | y | - | y motor |
|      -        | select_pr | - | EPICS PV that selects the phase plate used |
|      -        | d_spacing | - | Interplanar distance. Automatically updated when `.select_pr` is changed |
|      -        | offset_degrees | - | PR offset in degrees. This is only used when `.th` is used to switch polarization. |
|      -        | pzt | - | device that holds to PR pzt parameters and signals |
|      -        | - | localDC |  |
|      -        | - | center |  |
|      -        | - | offset_degrees | PR offset in degrees. This is only used when `.pzt.localDC` is used to switch polarization. This updates the `.offset_microns` value. |
|      -        | - | offset_microns | PR offset in microns, value is tied to the `.offset_degrees` via the `.conversion_factor` |
|      -        | - | conversion_factor | |
|      -        | - | remote_setpoint | |
|      -        | - | remote_readback | |
|      -        | - | servoOn | |
|      -        | - | servoOff | |
|      -        | - | servoStatus | |
|      -        | - | selectDC | |
|      -        | - | selectAC | |
|      -        | - | ACstatus | |

### Toroidal and Flat Mirrors

| Device | Component | Description |
| :----: | :-------: | :---------- |
|  toroidal_mirror  | - | Toroidal mirror |
| - | bender | |
| - | bender | |
| - | bender | |

### Slits

### Scalers

### Filters

### Diffractometer

### Detectors

### Magnet

### Lakeshores

### Other motors
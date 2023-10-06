More info in issue [#2972](https://github.com/Esri/calcite-design-system/issues/2972)

## Goals
### 1. Improve developer experience
Make all components work together seamlessly in complex interfaces by 
* standardizing padding
* standardizing font size
* standardizing the amount of change between scales
* standardizing the behavior of nested components when content increases the parent's height
* and by avoiding fixed dimensions.

### 2. Improve designer experience
Define a simple set of rules (3 to 5) for
* spacing
* font size
* the amount of change between scales
* how nested components behave when content increases the parent's height.

### 3. Third rule
Have a third rule because three things seem cooler than two.

## General observations from a component-wide audit
* The x-spacing is either more than or the same as the y-spacing.
* The spacing increments between scales is 0.25.
* The font-size increments between scales is 0.125.
* Some components allow content and padding to determine height.
  - I propose this as the preferred approach.
* Some components set a fixed height.

## Proposed scaling
| scale small | default x-scale | default y-scale | scale large |
|:---------------:|:---------------:|:-----------:|:-----------:|
| _-0.25_<br/>-4px | **0.75**<br/>12px | **0.5**<br/>8px | _+0.25_<br/>+4px |

## Proposed scaling simplified
| scale small | default x-scale | default y-scale | scale large |
|:---------------:|:---------------:|:-----------:|:-----------:|
| _-0.25_<br/>-4px | **0.5**<br/>8px | **0.5**<br/>8px | _+0.25_<br/>+4px |

## Propose font scaling
| font small | default font | font large |
|:------------:|:----------:|:----------:|
| _-0.125_<br/>-2px | **0.875**<br/>14px | _+0.125_<br/>+2px |

### Notes on the table
- All units are in `rem`s.
- "S", "M", and "L" are for scale.
- "x" and "y" are for x-scale and y-scale.
- "f" is for font-size.
- last two columns are for general increments between scales.

| A              | Sx        | Sy        | Sf        | Mx        | My        | Mf        | Lx         | Ly         | Lf        | spacing   | font            |
| -------------- | :-------- | :-------- | :-------- | :-------- | :-------- | :-------- | :--------- | :--------- | :-------- | :-------- | :-------------- |
| accordion      | na        |
| accordion-item | 0.5       | 0.25      | **0.75**  | 0.75      | 0.5       | **0.875** | 1.0        | 0.75       | **1.0**   | 0.25      | **0.125**       |
| action         | 0.5       | 0.5       | **0.75**  | 1.0       | 1.0       | **0.875** | 1.25       | 1.25       | **1.0**   | 0.5, 0.25 | **0.125**       |
| action-group   | na        |
| action-menu    | na        |
| action-pad     | na        |
| action-bar     | na        |
| alert          | 0.5       | 0.5       | **0.875** | 0.75      | 0.75      | **1.0**   | 1.0        | 1.0        | **1.125** | 0.25      | **0.125**       |
| avatar         | 1.5 fixed | 1.5 fixed | **0.625** | 2.0 fixed | 2.0 fixed | **0.75**  | 2.75 fixed | 2.75 fixed | **1.0**   | 0.5, 0.75 | **0.125, 0.25** |

| B             | Sx  | Sy  | Sf       | Mx   | My           | Mf        | Lx   | Ly   | Lf      | spacing | font      |
| ------------- | :-- | :-- | :------- | :--- | :----------- | :-------- | :--- | :--- | :------ | :------ | :-------- |
| block         | na  | na  | na       | 0    | 0.75         | **0.875** | na   | na   | na      | na      | na        |
| block-section | na  | na  | na       | 0    | 0.75 (combo) | **0.875** | na   | na   | na      | na      | na        |
| button        | 7px | 3px | **0.75** | 11px | 7px          | **0.875** | 15px | 11px | **1.0** | ???     | **0.125** |

| C                      | Sx        | Sy               | Sf       | Mx        | My               | Mf        | Lx       | Ly              | Lf        | spacing | font      |
| ---------------------- | :-------- | :--------------- | :------- | :-------- | :--------------- | :-------- | :------- | :-------------- | :-------- | :------ | :-------- |
| card                   | na        | na               | na       | 0.75      | 0.75             | **0.875** | na       | na              | na        | na      | na        |
| checkbox               | 0.75      | 0.75             | na       | 0.875     | 0.875            | na        | 1        | 1               | na        | 0.125   | na        |
| chip                   | 0.5, 0.25 | 1.5 fixed        | **0.75** | 0.75, 6px | 2 fixed          | **0.875** | 1.0, 0.5 | 2.75 fixed      | **1.0**   | 0.25    | **0.125** |
| color-picker           | 0.75      | 0.75 (1.5 fixed) | **0.75** | 0.75      | 0.75 (1.5 fixed) | **0.75**  | 1.0      | 1.0 (2.0 fixed) | **0.875** | --      | --        |
| color-picker-hex-input |           |                  |          |
| color-picker-swatch    |           |                  |          |
| combobox               | 0.5       | 1.5 fixed        | **0.75** | 0.75      | 2.0 fixed        | **0.875** | 1.0      | 2.75 fixed      | **1.0**   | _0.25_  | **0.125** |
| combobox-item          | 0.5       | 0.5              | **0.75** | 0.75      | 0.75             | **0.875** | 1.0      | 1.0             | **1.0**   | 0.25    | **0.125** |

| D                        | Sx   | Sy  | Sf       | Mx   | My   | Mf      | Lx   | Ly  | Lf        | spacing  | font |
| ------------------------ | :--- | :-- | :------- | :--- | :--- | :------ | :--- | :-- | :-------- | :------- | :--- |
| date-picker              | 0.25 | 0.5 | **0.75** | 0.25 | 0.75 | **1.0** | 0.25 | 1.0 | **1.125** | 00, 0.25 | --   |
| date-picker-day          | 0.0 | 0.125 | **0.75** | 0.25 | 0.25 | **0.875** | 0.25 | 0.25 | **1.0** | -- | **0.125** |
| date-picker-month        | --  |     |          |      |      |         |      |     |           |          |      |
| date-picker-month-header | 0.25 | 0.5 | **0.875** | 0.25 | 0.75 | **1.0** | 0.25 | 1.0 | **1.125** |00, 0.25 | **0.125** |
| dropdown                 | na |     |          |      |      |         |      |     |           |          |      |
| dropdown-group           | na |     |          |      |      |         |      |     |           |          |      |
| dropdown-item            | 1.5, 0.5 | 0.25 | **0.75** | 2.0, 0.75 | 0.5 | **0.875** | 2.5, 1.0 | 0.75 | **1.0** | 0.5, 0.25 | **0.125** |

| F-H    | Sx  | Sy  | Sf  | Mx  | My  | Mf  | Lx  | Ly  | Lf  | spacing | font |
| ------ | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :------ | :--- |
| fab    | see Button |     |     |     |     |     |     |     |     |         |      |
| filter | na | na |na | 2.5, 0.75 | 2 (fixed height)| 0.875 | na | na | na | na | na |
| flow   | na |     |     |     |     |     |     |     |     |         |      |
| graph  | na |     |     |     |     |     |     |     |     |         |      |
| handle | na | na | na | 0.25 | 0.75 | na (icon only) |na | na | na | na | na |

| I                               | Sx  | Sy  | Sf  | Mx  | My  | Mf  | Lx  | Ly  | Lf  | spacing | font |
| ------------------------------- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :------ | :--- |
| icon                            | 1.0 width | 1.0 height | na | 1.5 width | 1.5 height | na | 2.0 width | 2.0 height| na | 0.5 | na |
| inline-editable                 | 0, 0.5 |1.5 fixed | **0.75** | 0, 0.75 | 2.0 fixed | **0.875** | 0, 1.0 | 2.75 fixed |**1.0** | 0.5, 0.75 | **0.125** |
| input (including all the types) | 0.5 | 1.5 fixed| **0.75** | 0.75 |2.0 fixed | **0.875** | 1.0 | 2.75 fixed | **1.0** | 0.25, (see above) | **0.125** |
| input-message                   | 0.5  | na | **0.625** | 0.5 | na | **0.75** | 0.5 | na | **0.875** | 0.0 | **0.125** |
| input-time-picker               |     |     |     |     |     |     |     |     |     |         |      |

| L               | Sx  | Sy  | Sf  | Mx  | My  | Mf  | Lx  | Ly  | Lf  | spacing | font |
| --------------- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :------ | :--- |
| label           | 0.0 | 0.5 | **0.75** | 0.0 | 0.75 | **0.875** | 0.0 | 1.0 | **1.0** | 0.25 | **0.125** |
| link            | See note below. |
| list            |  na |     |     |     |     |     |     |     |     |         |      |
| list-item       | na | na | na | 0.75 | 0.5 | **0.75** | na | na | na | na | na |
| list-item-group | na | na | na | 0.75 | 0.75 | **0.875** | na | na | na | na | na |
| loader (inline) | 0.75 width | 0.75 height | na | 1.0 width| 1.0 height | na | 1.25 width| 1.25 height | na | 0.25 | na |
| loader          | 2.0 width| 2.0 height | **0.75** | 4.0 width | 4.0 height | **0.75** | 6.0 width| 6.0 height | **0.75** |  2.0 | 0.0 |

Link doesn't use scales. It uses font-size classes.


| M-O          | Sx  | Sy  | Sf  | Mx  | My  | Mf  | Lx  | Ly  | Lf  | spacing | font |
| ------------ | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :------ | :--- |
| modal        | 1.0 (body)| 0.75 (body) | **1.0** | 1.25 (body) | 1.0 (body) | **1.0** | 1.5 (body) | 1.25 (body) | **1.0** | 0.25 | -- |
| notice       | 0.5 | 0.5 |**0.875 & 0.75**| 1.0 | 0.75 | **1.0 & 0.875** | 1.25 | 1.0 | **1.125 & 1.0** | -- | **0.125** |
| option       | na |     |     |     |     |     |     |     |     |         |      |
| option-group | na |     |     |     |     |     |     |     |     |         |      |

| P                              | Sx  | Sy  | Sf  | Mx  | My  | Mf  | Lx  | Ly  | Lf  | spacing | font |
| ------------------------------ | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :------ | :--- |
| pagination                     | 0.5 | 0.25 | **0.75** | 0.75 | 0.5| **0.875** | 1.0 | 0.75 | **1.0** | 0.25 | **0.125**|
| panel                          | na | na | na | 1.0 | 1.0 | **1.0** (heading) | na | na | na | na | na |
| pick-list                      | na |     |     |     |     |     |     |     |     |         |      |
| pick-list-item                 | na | na | na | 0.75 | 0.5 | **0.75** | na | na | na | na | na |
| pick-list-item-group (heading) | na | na | na | 1.0 | 0.5 | **0.875** | na | na | na | na | na |
| popover (and popover-manager?) |     |     |     |     |     |     |     |     |     |         |      |
| progress                       |     |     |     |     |     |     |     |     |     |         |      |

| R                  | Sx  | Sy  | Sf  | Mx  | My  | Mf  | Lx  | Ly  | Lf  | spacing | font |
| ------------------ | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :------ | :--- |
| radio              | 0.75 width| 0.75 height | na | 0.875 width | 0.875 width | na | 1.0 width | 1.0 height | na | 0.125 | na |
| radio-button       | 0.5 | 0.5 | **0.75** | 0.5 | 0.75 | **0.875** | 0.75 | 1.0 | **1.0** | -- | **0.125** |
| radio-button-group | 1.0 | 0 | na | 1.25 | 0 | na | 1.5 | 0 | na | 0.25 | na |
| radio-group        |     |     |     |     |     |     |     |     |     |         |      |
| radio-group-item   |     |     |     |     |     |     |     |     |     |         |      |
| rating             |     |     |     |     |     |     |     |     |     |         |      |

| S                | Sx  | Sy  | Sf  | Mx  | My  | Mf  | Lx  | Ly  | Lf  | spacing | font |
| ---------------- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :------ | :--- |
| scrim            |     |     |     |     |     |     |     |     |     |         |      |
| select           | 0.5 | 1.25 height | **0.75** | 0.75 | 2.0 height | **0.875** | 1.0 | 44px | 1.0 | 0.25 | -- |
| shell            | na |     |     |     |     |     |     |     |     |         |      |
| shell-center-row | na |     |     |     |     |     |     |     |     |         |      |
| shell-panel      | na |     |     |     |     |     |     |     |     |         |      |
| slider           |     |     |     |     |     |     |     |     |     |         |      |
| sortable-list    |     |     |     |     |     |     |     |     |     |         |      |
| split-button     |     |     |     |     |     |     |     |     |     |         |      |
| stepper          | na |     |     |     |     |     |     |     |     |         |      |
| stepper-item     | 0.75 | 1.0 | **0.75** | 1.0 | 1.25 | **1.0** | 1.25 | 1.5 | **1.125** | 0.25 | -- |
| switch           | 1.5 | 0.75 | na | 2.0 | 1.0 | na | 3.0 | 1.5 | na | 2x | na |

| T1                | Sx  | Sy  | Sf  | Mx  | My  | Mf  | Lx  | Ly  | Lf  | spacing | font |
| ----------------- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :------ | :--- |
| tabs              | 0.75 | 0.75 | **1.0** | 0.5 | 0.5 | **1.0** | 1.0 | 1.0 | **1.0 ** | -- | 0.0 |
| tab-nav           | 0.25 | 0.25 | na | 0.25 | 0.25 | na | 0.25 | 0.25 | na | 0.0 | na |
| tab-title         | 0.5 | 0.25 | **0.75** | 0.75 | 0.5 | **0.875** | 1.0 | 0.75 | **1.0** | 0.25 | **0.125** |
| tab               | 0.0 | 0.25 | **0.75** | 0.0 | 0.5 | **0.875** | 0.0 | 0.75 | **1.0** | 0.25 | **0.125** |
| tile              | na | na | na | 0.75 | 0.75 | **0.875** | na | na | na | na | na |
| tile-select       |     |     |     |     |     |     |     |     |     |         |      |
| tile-select-group | na |     |     |     |     |     |     |     |     |         |      |
| time-picker       |     |     |     |     |     |     |     |     |     |         |      |

| T-V                            | Sx  | Sy  | Sf  | Mx  | My  | Mf  | Lx  | Ly  | Lf  | spacing | font |
| ------------------------------ | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :------ | :--- |
| tip                            | na | na | na | 1.0 | 1.0 | **1.0 / 0.875** | na | na | na| na | na |
| tip-group                      |     |     |     |     |     |     |     |     |     |         |      |
| tip-manager                    | na | na | na | 1.0 | 0.0 | **1.125** | na | na | na | na | na |
| tooltip (and tooltip-manager?) | na | na | na | 1.0 | 0.75 | **0.75** | na | na | na | na | na |
| tree                           | na |     |     |     |     |     |     |     |     |         |      |
| tree-item                      | 0.0 | 0.25 | **0.75** | 0.0 | 0.5 | **0.875** | 0.0 | 0.75 | 1.0 | 0.25 | **0.125** |
| value-list                     | na |     |     |     |     |     |     |     |     |         |      |
| value-list-item                |  see pick-list-item   |     |     |     |     |     |     |     |     |         |      |

Refer to [#3081](https://github.com/Esri/calcite-components/issues/3081) and [#3491](https://github.com/Esri/calcite-components/issues/3491)


## Goals

* Standardize the use of `--calcite-animation-timing` global prop across component to declare duration time for animations/transitions
* Identify different levels of animation/transition duration time (Ex: slow: 300ms, medium: 150ms, fast : 100ms) required.

## Observation from component audit

* Components have transition duration time ranging from 80ms to 300ms.
* There is no incremental value for the durations.
* Some components have different duration times for properties within the same class.

### List of Components with Animation/Transition durations other than 150ms

- calcite-slider
  [L85](https://github.com/Esri/calcite-components/blob/d811d1c8c6fd475afd3c1cfaab31415b7a135da7/src/components/calcite-tree-item/calcite-tree-item.scss#L85), 

| Component       | 50ms          | 100ms        | 180ms         | 200ms        |  300ms      |
| --------------- | ------------- |--------------| ------------- | -----------  | ----------- |
| calcite-slider  | [L335](https://github.com/Esri/calcite-components/blob/13cbc7c27d3ca088877b7e7f32b8abe8d819f520/src/components/calcite-slider/calcite-slider.scss#L335)  | [L103](https://github.com/Esri/calcite-components/blob/13cbc7c27d3ca088877b7e7f32b8abe8d819f520/src/components/calcite-slider/calcite-slider.scss#L103)|    
| calcite-scrim   | | | | [L30](https://github.com/Esri/calcite-components/blob/4250c44f4cca8d9bb1c3495233ce3ec87dc7bc83/src/components/calcite-scrim/calcite-scrim.scss#L30) |
| calcite-radio-grp-item | |[L6](https://github.com/Esri/calcite-components/blob/1d582f2d5e5ceba9379b64a658de9a581dbae151/src/components/calcite-radio-group-item/calcite-radio-group-item.scss#L6) , [L17](https://github.com/Esri/calcite-components/blob/1d582f2d5e5ceba9379b64a658de9a581dbae151/src/components/calcite-radio-group-item/calcite-radio-group-item.scss#L17) | |
| calcite-modal | | | | |[L80](https://github.com/Esri/calcite-components/blob/a154b43e9ae9b07ec8852e3fa08e7bcea6a4b1be/src/components/calcite-modal/calcite-modal.scss#L80),[L69](https://github.com/Esri/calcite-components/blob/a154b43e9ae9b07ec8852e3fa08e7bcea6a4b1be/src/components/calcite-modal/calcite-modal.scss#L69),[L23](https://github.com/Esri/calcite-components/blob/a154b43e9ae9b07ec8852e3fa08e7bcea6a4b1be/src/components/calcite-modal/calcite-modal.scss#L23) |
|calcite-loader| |[L112](https://github.com/Esri/calcite-components/blob/13cbc7c27d3ca088877b7e7f32b8abe8d819f520/src/components/calcite-loader/calcite-loader.scss#L112) | [L156](https://github.com/Esri/calcite-components/blob/13cbc7c27d3ca088877b7e7f32b8abe8d819f520/src/components/calcite-loader/calcite-loader.scss#L156)|[L149](https://github.com/Esri/calcite-components/blob/13cbc7c27d3ca088877b7e7f32b8abe8d819f520/src/components/calcite-loader/calcite-loader.scss#L149),[L163](https://github.com/Esri/calcite-components/blob/13cbc7c27d3ca088877b7e7f32b8abe8d819f520/src/components/calcite-loader/calcite-loader.scss#L163) | |
|calcite-link| | | | | [L84](https://github.com/Esri/calcite-components/blob/47433942db7655b65627b557881feb879df290b8/src/components/calcite-link/calcite-link.scss#L84)|
|calcite-color-picker | |[L208](https://github.com/Esri/calcite-components/blob/e290c4cead95a02fa07f1deea8581e405270d51d/src/components/calcite-color-picker/calcite-color-picker.scss#L208) | | | |
|calcite-button| | | | | [L233](https://github.com/Esri/calcite-components/blob/237c8a39e5e6fd06c14222b9089643a804fa3918/src/components/calcite-button/calcite-button.scss#L233) |
|calcite-alert| | | | | [L104](https://github.com/Esri/calcite-components/blob/c7b2b2cde72296680c9e08cce705d2b8017b6984/src/components/calcite-alert/calcite-alert.scss#L104)|
| calcite-action-pad | | | | | [L3](https://github.com/Esri/calcite-components/blob/f851d53e545303782c16cc723b5e2ef2e871dd9d/src/components/calcite-action-pad/calcite-action-pad.scss#L3)|
| calcite-block | | | | | [L145](https://github.com/Esri/calcite-components/blob/b72a97d29d2ac43693a17d4799b2128913cea6b5/src/components/calcite-block/calcite-block.scss#L145) |
| calcite-shell | | | | | [L88](https://github.com/Esri/calcite-components/blob/b72a97d29d2ac43693a17d4799b2128913cea6b5/src/components/calcite-shell/calcite-shell.scss#L88) |
| calcite-shell-center-row | | | | | [L23](https://github.com/Esri/calcite-components/blob/f851d53e545303782c16cc723b5e2ef2e871dd9d/src/components/calcite-shell-center-row/calcite-shell-center-row.scss#L23) |


Proposed Solution

* Components with transition/animation duration set to 180ms & 200ms can be matched to global prop value 150ms
* Create multiple global prop variables with different intervals such as slow (300ms), medium(150ms) and quick (100ms)
  ```
   --calcite-animation-timing-medium : 150ms
   --calcite-animation-timing-quick : 100ms
   --calcite-animation-timing-slow: 300ms
  ```




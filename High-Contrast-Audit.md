# High contrast accessiblity audit for calcite-components #

### Background ###
High contrast mode is a special rendering mode on Windows that applies forced colors and simplifies visual elements throughout the entire platform. This mode is an accessiblity feature of Windows and used by people with low vision or visual acuity issues. High contrast mode severally changes the way that websites are rendered on all Windows browsers.

**References**
1. [Enabling high contrast and customizing it (Windows 10 & 11)](https://support.microsoft.com/en-us/windows/change-color-contrast-in-windows-fedc744c-90ac-69df-aed5-c8a90125e696)
2. [Styling Edge for Windows high contrast mode](https://blogs.windows.com/msedgedev/2020/09/17/styling-for-windows-high-contrast-with-new-standards-for-forced-colors/)
3. [`forced-colors` media query (Modern browser support)](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/forced-colors)
4. [`-ms-high-contrast` media query (IE11 and Legacy Edge support)](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/forced-colors)
5. [forced-colors W3C standards](https://www.w3.org/TR/css-color-adjust-1/#forced-colors-properties)

#### Baseline rendering of native elements and system colors ####

|Default|HC Chromium|HC Firefox|
|-|-|-|
<img width="500" alt="baseline-default" src="https://user-images.githubusercontent.com/142636/149374315-57db1d2a-0714-49d5-8345-8c2cf1919edc.png">|<img width="500" alt="baseline-hc-chr" src="https://user-images.githubusercontent.com/142636/149374339-1c4b1ee3-d6fe-4b78-9bf6-9d5373813d4b.png">|<img width="500" alt="baseline-hc-ff" src="https://user-images.githubusercontent.com/142636/149374379-85f2fd80-7eaa-4957-a3a1-85df2f59f69f.png">|

#### Rendering specifics ####

Chromium-based browsers (Edge and Chrome) and Firefox both respect the forced color and style adjustments of Windows in high contrast mode. Both browsers types use the system colors rather than user specified colors for most elements. The deprecated `-ms-high-contrast` query still works on Edge, but is expected to be removed "soon". The system colors names and specification is often seen as deprecated as well, but that is the recommended way to specify a color and have it work in high contrast mode. `Canvas` and `CanvasText` are meant to replace `Window` and `WindowText` and are currently supported in both browser types on Windows. Other than that difference the MDN article on `-ms-high-contrast` linked above has the other system color names that one can use.

While both browser types render high contrast, there are some obvious differences between the browsers. The most obvious difference is in rendering SVGs with a `fill` of `currentColor`. Chromium on Windows has a specific user-agent style for SVG that sets `forced-color-adjust: none`. This allows one to easily set the color on an SVG in those browswers. However, there is no guaranty that the SVG will have appropiate contrast or even be visible. On Firefox, SVG's currentColor is forced to the WindowText/CanvasText color. This ensures that the icon is visible, but eliminates any color information that the SVG is expected to convey. Another, less obvious difference is that Chromium also sets the value of the `prefers-color-scheme` in high contrast mode depending on the Window/Canvas color used by the high contrast theme. High contrast themes with backgrounds below a certain lumonosity get `prefers-color-scheme: dark` while background values above that threshold get `prefers-color-scheme: light` set, regardless of other system preferences. This is not the case in Firefox, which follows the system preference and defaults to `prefers-color-scheme: light` regardless of the actual theme colors. Because of the way that Firefox overwrites SVG `currentColor` along with the other rendering changes, the value of `prefers-color-scheme` has little impact on what the user sees. In Chromium, the primary difference is also in SVG's. Since they maintain the CSS specified color for `currentColor`, if there are different color values depending on the `prefers-color-scheme` value then they are seen by the user.

#### Known issues ####

The most notable changes with high contrast mode are that box-shadow and background-color compute to `none`. This means that any component attempting to show state or other information using either of these properties will not show properly if at all. An obvious example of this is the `calcite-switch` component. It provides no obvious information about its checked state in high contrast. The difference in the way that SVG's are rendered causes issues with the `calcite-checkbox` component on Firefox and the "neutral" colored buttons with symbols on Chromium browsers.

### Comparison Table ###

|Component|Default|HC Chromium|HC Firefox|Notes|
|-|-|-|-|-|
|Checkbox|<img width="360" alt="checkbox-default" src="https://user-images.githubusercontent.com/142636/149246961-6dd452f3-22a3-4246-88a9-b615baae7f5f.png">|<img width="360" alt="checkbox-hc-chr" src="https://user-images.githubusercontent.com/142636/149246989-103f7b7c-9c38-4901-8b74-dcb4b0f4ee26.png">|<img width="360" alt="checkbox-hc-ff" src="https://user-images.githubusercontent.com/142636/149247045-dc87bf90-17d8-4a11-9500-edfa0bc23146.png">|FF has trouble with current implementation, but Chromium renders acceptably|
|Switch|<img width="360" alt="switch-default" src="https://user-images.githubusercontent.com/142636/149253558-b1889b58-56ba-4a0c-a741-46c5d9e274bf.png">|<img width="360" alt="switch-hc" src="https://user-images.githubusercontent.com/142636/149253593-005858c8-e9ba-40b4-b733-3518c6a5bf2a.png">| Firefox same as Chromium | The switched or checked state is not visible in High Contrast browsers|
|Input - text|<img width="360" alt="inputs-text-default" src="https://user-images.githubusercontent.com/142636/149253960-3a8636f0-387e-4927-b29b-bf0a6c5e7c6d.png">|<img width="360" alt="inputs-text-hc-chr" src="https://user-images.githubusercontent.com/142636/149253991-b2a572e9-7159-4a17-9dd3-dee5da23c1bd.png">|<img width="360" alt="inputs-text-hc-ff" src="https://user-images.githubusercontent.com/142636/149254052-fd2cbaf1-a174-4506-a486-763d64d4b18c.png">|FF renders native input placeholders significantly differently than Chromium|
|Input - numeric|<img width="360" alt="inputs-numeric-default" src="https://user-images.githubusercontent.com/142636/149254249-c2593b71-fd4e-4e04-98d8-b4291e6cc255.png">|<img width="360" alt="inputs-numeric-hc-chr" src="https://user-images.githubusercontent.com/142636/149254276-decc5986-82cb-4513-b1db-4fc32e91b0bb.png">|<img width="360" alt="inputs-numeric-hc-ff" src="https://user-images.githubusercontent.com/142636/149254306-53063832-4f11-43d4-a9dc-9d740b2164fa.png">|Numeric inputs look useable on both high contrast browsers|
|Inputs - misc|<img width="360" alt="inputs-misc-default" src="https://user-images.githubusercontent.com/142636/149254713-29060ac4-f866-4140-95d9-6a9c1cbd36d7.png">|<img width="360" alt="inputs-misc-hc-chr" src="https://user-images.githubusercontent.com/142636/149254724-4c95c796-10ed-4e5d-9a6d-7ca25c96a306.png">|<img width="360" alt="inputs-misc-hc-ff" src="https://user-images.githubusercontent.com/142636/149254733-091cc272-6d32-4f09-b4c2-b09d91b84432.png">| All of these native input types look useable in high contrast browsers |
|Input - states|<img width="360" alt="inputs-states-default" src="https://user-images.githubusercontent.com/142636/149259659-b6b48136-c12e-4058-8dbe-81dd81520961.png">|<img width="360" alt="inputs-states-hc-chr" src="https://user-images.githubusercontent.com/142636/149259687-6b36e121-bec3-42e7-bc8e-bcfe7d525352.png">|<img width="360" alt="inputs-states-hc-ff" src="https://user-images.githubusercontent.com/142636/149259740-68dbefc6-c857-46bf-aa69-07711de20616.png">|FF renders disabled inputs strangely but that is its "native" way|
Inputs - messages|<img width="360" alt="inputs-messages-default" src="https://user-images.githubusercontent.com/142636/149261189-93ad4e90-b713-46b9-aa07-869d3d2a1f70.png">|<img width="360" alt="inputs-messages-hc-chr" src="https://user-images.githubusercontent.com/142636/149261211-22268510-3985-4dca-8fc3-2e69d298da80.png">|<img width="360" alt="inputs-messages-hc-ff" src="https://user-images.githubusercontent.com/142636/149261221-b50c38cf-8fb7-494a-9e9e-12391924cb89.png">|The forced color matching of SVG to text color in FF makes it so that there is very little inherent contrast|
Inputs - error state|<img width="545" alt="inputs-errors-default" src="https://user-images.githubusercontent.com/142636/149261696-a7450dc1-3a1f-4d64-a5da-7550e4f90eca.png">|<img width="435" alt="inputs-errors-hc-chr" src="https://user-images.githubusercontent.com/142636/149261704-6c6af762-78b1-4a7d-91cb-6bbb63e628cc.png">|<img width="417" alt="inputs-errors-hc-ff" src="https://user-images.githubusercontent.com/142636/149261719-64a93555-308e-498b-b89d-eb010c4b5403.png">|The lack of a border and border color in high contrast mode makes it hard to see any difference in the field itself|











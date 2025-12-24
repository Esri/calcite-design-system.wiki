# Internationalization (i18n)

Typically, components allow users to supply text values via slots and attributes, but there are cases where components need to take additional steps to support internationalization.

## Formatting

Formatting of values, such as numbers and dates, for display should use the [`Intl` APIs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl).

### Styling/Layout

To add right-to-left (RTL) support to your components you should use [CSS Logical properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Logical_Properties) within CSS. If you need to know direction in JavaScript, use the internal `getElementDir` helper in the dom utility.

Some CSS properties do not have logical equivalents. Such as...

- box-shadow
- text-shadow
- transform
- background-position

For these properties, you should use the internal `getElementDir` helper to apply the `CSS_UTILITY.rtl` class to your component.

## Translation (t9n)

The following section covers how to add built-in translation support to components.

### `useT9nController` pattern

This pattern enables components to support built-in translations. In order to support this, a component must:

1. Implement the `useT9nController`. Refer to [useT9n](https://qawebgis.esri.com/components/lumina/controllers/useT9n) doc for implementation specifications.
2. Add the translation bundles as described in the [documentation](https://qawebgis.esri.com/components/lumina/controllers/useT9n#_2-create-an-english-t9n-strings-file).
3. Add an appropriate E2E test by using the `t9n` common test helper.
4. For internal components that support public t9n components
   1. Do not implement the `useT9n` controller
   2. Use an internal `messages` property and its type should correspond to the parent component's messages type as described [here](https://qawebgis.esri.com/components/lumina/controllers/useT9n#sharing-strings-between-parent-and-sub-component).
5. Refer to the Calcite Translation Build Process flowchart (attached below) for a comprehensive guide to implementing built-in translation.
```mermaid
%%{ init: {
           "flowchart": { 
            "wrappingWidth": 320
            }                
           }
}%%

flowchart TD

GENERATEBUILDNOTE[T9n team creates a PR with message files from generate build. After the installation of the said PR in the default branch, every supported locale will return English strings. Ex: PR <a href="https://github.com/Esri/calcite-design-system/pull/13087/files">13087</a> ]
TRANSLATIONBUILDNOTE[T9n team creates a PR with translated strings. After the installation of the said PR in the default branch, every supported locale will return translated strings. Ex: PR <a href="https://github.com/Esri/calcite-design-system/pull/12311">12311</a> ]
ERRORNOTE["Installing code changes related to the useT9n controller without either translated strings or generated build message files in the default branch will lead to runtime <a herf="https://github.com/Esri/calcite-design-system/pull/10360#discussion_r1768999794"> errors </a> in supported locales. Local testing must be done in the <code>en</code> locale only because other supported locales will be unavailable."]
REMOVESTRINGNOTE[
Strings removed from the source message file will be removed from all supported locale message files during the next translation build. Developers need not to wait for the translation build & install changes to see the effect of removed strings in the component.]

A1[Calcite Component]
B1{Does the component have a t9n source message file? i.e., messages.json}
C1[&bull;Create a source message file with strings<br> &bull; Place the source file in the assets.<br> Ex: PR <a href="https://github.com/Esri/calcite-design-system/pull/10474">10474</a> ]
D1["&bull;Remove strings in the source message file<br> &bull; Update strings in the source message file<br> &bull; Add new strings in the source message file <br/> Ex: <a href="https://github.com/Esri/calcite-design-system/pull/13065">13065</a>" ]
E1[Install source file-related changes into the default branch]
F1[T9n team initiates a translation build <br> Frequency: Monthly]
G1[T9n team initiates a generate translation build <br> Frequency: Daily]
H1{Are translated strings or generate build message files installed in the default branch?}
I1{Has the useT9n controller been implemented in the component?}
I2{Has the useT9n controller been implemented in the component?}
K1[Implement the useT9n controller in the component]
J2[Implement the useT9n controller in the component]
J1[Access translated message strings in the component via the useT9n controller]
K2[Access translated message strings in the component via the useT9n controller]
L1[Install changes that use updated/new strings in component Ex: PR <a href="https://github.com/Esri/calcite-design-system/pull/13047">13047</a> ]
M1{Verify if either generated build translations or translated strings are installed in the default branch }
A1 --> B1
B1 -- Yes --> D1
B1 -- No --> C1
D1 --> E1
B1 ~~~ REMOVESTRINGNOTE
C1 --> E1
E1 --> F1
E1 --> G1 
F1 --- TRANSLATIONBUILDNOTE --> H1
G1 --- GENERATEBUILDNOTE --> H1
H1 -- Yes --> I1
H1 -- No --> I2
I1 -- Yes --> J1
I1 -- No --> K1
I2 -- Yes --> K2
I2 -- No --> J2
J1 --> L1
K1 --> L1
K2 --- ERRORNOTE 
J2 --- ERRORNOTE 
ERRORNOTE --> M1
M1 -- Yes --> L1
M1 -- No --> N1[Wait until either generated build translations or translated strings are installed in the default branch]

%%{init: {'flowchart': {'rankSpacing': 150}}}%%
classDef notes fill:#feff9c,color:#000000,text-align:justify;
class GENERATEBUILDNOTE,ERRORNOTE,TRANSLATIONBUILDNOTE,REMOVESTRINGNOTE notes;
```

#### Notes

- The internal `messages` property should be used as the source of truth for translations during rendering.
- List of supported locales can be found on our [Localization support page](https://developers.arcgis.com/calcite-design-system/localization/#locale-support).
- Placeholders in message bundle strings should:
  - Use the following syntax: `{placeholder}` (e.g., `Hello {userName}, my old friend. 👋`).
  - Have expressive name to provide context regarding its use.
- All Pull Requests related to t9n in Calcite Design System should follow [commit message format](https://github.com/Esri/calcite-design-system/blob/8a48508d1ed0edde2e7cade327d00db0df4150bd/CONTRIBUTING.md#commit-message-format).
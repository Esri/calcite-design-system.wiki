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

1. Implement the `useT9nController`. Please refer to [useT9n](https://qawebgis.esri.com/components/lumina/controllers/useT9n) doc for implementation specifications.
2. Add the translation bundles as mentioned in [docs](https://qawebgis.esri.com/components/lumina/controllers/useT9n#_2-create-an-english-t9n-strings-file).
3. Add an appropriate E2E test by using the `t9n` common test helper.
4. Internal components that support public t9n components
   1. Do not have to implement the `useT9n` controller
   2. Should use an internal `messages` property and its type should correspond to the parent component's messages type as mentioned [here](https://qawebgis.esri.com/components/lumina/controllers/useT9n#sharing-strings-between-parent-and-sub-component).
5. Please refer to Calcite Translation Build Process attached below:
```mermaid
flowchart TD
%%{init: {'flowchart': {'rankSpacing': 100}}}%%

A1[Calcite component]
B1{has t9n source message file? i.e., messages.json}
C1[add source file message.json]
D1["remove string(s) in source message file<br>update string(s) in source message file<br>Add new string(s) in source message file"]
E1[Install source file only into default branch]
F1[messages sent for translations by t9nTeam]
G1[messages sent for generate build translations by t9nTeam]
H1{Are translated message files installed in default branch?}
I1{has useT9n controller implemented in component?}
I2{has useT9n controller implemented in component?}
J1[implement useT9n controller in component]
J2[implement useT9n controller in component]
K1[Access new message string in component via useT9n controller]
K2[Access new message string in component via useT9n controller]
L1[Install component code changes related to useT9n & message strings into default branch]
M1{ verify if either of generate build translations or real translations are installed in default branch}
A1 --> B1
B1 -- Yes --> D1
B1 -- No --> C1
D1 --> E1
C1 --> E1
E1 --> F1
E1 --> G1
F1 --> H1
G1 --> H1
H1 -- Yes --> I1
H1 -- No --> I2
I1 -- Yes --> K1
I2 -- Yes --> K2
I1 -- No --> J1
I2 -- No --> J2
K2 --> M1
J2 --> M1
J1 --> L1
K1 --> L1
M1 -- Yes --> L1
M1 -- No --> N1[wait until either of generate build translations or real translations are installed in default branch]
```

#### Notes

- The internal `messages` property should be used as the source of truth for translations in rendering.
- List of supported locales can be found on our [Localization support page](https://developers.arcgis.com/calcite-design-system/localization/#locale-support).
- Placeholders in message bundle strings should:
  - Use the following syntax: `{placeholder}` (e.g., `Hello {userName}, my old friend. 👋`).
  - Have an expressive name to provide context regarding its use.
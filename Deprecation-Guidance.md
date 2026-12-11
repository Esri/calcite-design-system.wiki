This page outlines general guidance for deprecating and removing components, component APIs (property, method, slot, event, etc.), and design tokens.

## General guidance

Follow the shared [Web GIS guidance for managing breaking changes](https://webgis.esri.com/sdk/resources/versioning#managing-breaking-changes) for preserving compatibility, providing migration paths, and communicating changes. Where an automated migration is practical, see the [codemod guidance](https://webgis.esri.com/sdk/resources/versioning#codemods).

The support windows and notice format below are specific to Calcite.

## Deprecation notices

Follow the [API Extractor `@deprecated` reference](https://webgis.esri.com/references/api-extractor/tags-reference#deprecated) for marking API declarations and linking alternatives. Apply the tag in the component's TSX file, including [slot-interface members](Documentation-Conventions#slots) and [component-token metadata](Tokens-Documentation#component-tokens).
The documentation site will render the notice as a chip alongside the note in the API reference section.

Deprecation and removal versions must be included when documenting deprecations:

- **@deprecated in v2.0.0, removal target v3.0.0 - Use the `<property|event|method>` instead**.

## Recommended removal timelines

These are general guidelines and may vary depending on impact, migration complexity, and user feedback.

| Type          | Recommended support window                                    |
| ------------- | ------------------------------------------------------------- |
| Components    | 1 full major release cycle after deprecation <br/><br/> Ex. a component deprecated during 5.x must be supported for all of 6.x, and then removed in 7.0 |
| Component API | Closest or next major release depending on deprecation timing |
| Design tokens | 1 to 2 major release cycles depending on impact               |

### Example removal targets

| Deprecated item | Deprecated in | Example removal target | Notes                                                                                          |
| --------------- | ------------- | ---------------------- | ---------------------------------------------------------------------------------------------- |
| Component       | `5.0`         | `7.0`                  | Components should generally remain available for at least 2 major release cycles               |
| Component API   | `5.0`         | `6.0`                  | APIs are typically removed in the closest or next major release depending on timing and impact |
| Design token    | `4.0`         | `5.0` or `6.0`         | Token removals depend on migration impact and adoption                                         |

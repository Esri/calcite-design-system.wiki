## Overview
* Use **props** for simple string content, e.g. "heading", "summary", "title" , etc.
* Use **slots** for rich content including our own components. Slots should be used when adding content external to the specific component, such as icons. 
* Some props indicate enabling a feature or activating a state and don't explicitly indicate adding/removing content, e.g. "removable" in ValueListItem. These properties can also benefit from using standardized slots.
* A "content" slot should be included inside a component's default hit area. It is intended for content that is decorative/indicative and probably doesn’t need its own hit area.
* An "action" slot should be included outside the default hit area to allow it to have its own hit area. This is intended for components that need more complex interactions.


## Goals
* Reduce property bloat
* Standardize props
* Standardize slots
* Standardize how hit areas (hover, etc.) work
* Enable flexibility


## Action Items
* Review places where we disallow the default slot
* Refactor components to use slots when adding external content, e.g. Button should have ``content-start`` and ``content-end`` slots in place of ``icon-start`` and ``icon-end`` properties.
* For now, retain existing properties, e.g. ``icon-start`` in Button or ``icon`` in Action. Let those properties remain as convenience properties and consider for deprecation on a case-by-case basis.
* Components will include styles for known ::slotted components.


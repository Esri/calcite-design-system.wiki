After porting components from calcite-app-components, there are a number of components that have structural and functional overlap. Some of these may also have different use cases.

## Alert, Notice, Tip, and Card

### Alert
Conveys timely information and appears on a layer above the interface.

### Notice
Conveys inline information such as warnings, errors, or general information.

### Tip
Convey general or on-boarding information.

### Card
Convey introductory information that can lead to more content.

### Anatomy overlaps

| Component | Image | body text | "more" link | footer | "stackable" with count | 
|-----------|-------|-----------|-------------|--------|------------------------|
| Alert | ❌  | ✔️  | ✔️ | ❌ | ✔️ |
| Notice | ❌  | ✔️  | ✔️ | ❌ | ❌  |
| Tip | ✔️ | ✔️ | ✔️ | ❌  | ❌  |
| Card | ✔️ | ✔️ | ❌  | ✔️ | ❌  |

### Tip Manager
The Tip Manager is related in that it is a carousel that houses Tips. Notice and Card does not have this kind of thing.
After porting components from calcite-app-components, there are a number of components that have structural and functional overlap. Some of these may also have different use cases.

## Alert, Notice, Tip, Tile, and Card
There are some overlaps among these in concept and structure. There are also diverging ways of using these components. For instance, Alert and Notice have slots for heading (`[component]-title`), Card has a simple `title` slot, Tile and Tip have a `heading` property. All this to say that along with the overlaps there are a lot of discrepancies.

### Alert
Conveys timely information and appears on a layer above the interface.

### Notice
Conveys inline information such as warnings, errors, or general information.

### Tip
Convey general or on-boarding information.

### Tile

### Card
Convey introductory information that can lead to more content.

### Anatomy overlaps

| Component | icon | image | heading | body text | "more" link | footer | dismissible | "stackable" with count | 
|----------:|:-----|:-----:|:--------:|:---------:|:-----------:|:------:|:-----------:|:----------------------:|
| Alert | ✔️ | ❌  | ✔️ | ✔️ | ✔️ | ❌ | ✔️ | ✔️ |
| Notice | ✔️ | ❌  | ✔️ | ✔️  | ✔️ | ❌ | ✔️ | ❌  |
| Tip | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ❌  |  ✔️ |❌  |
| Tile | ✔️ | ❌  | ✔️ | ✔️ | ❌  | ❌  | ❌  | ❌  |
| Card | ❌  | ✔️ | ✔️ | ✔️ | ❌  | ✔️ | ❌  | ❌  |

### Tip Manager
The Tip Manager is related in that it is a carousel that houses Tips. Notice and Card does not have this kind of thing.
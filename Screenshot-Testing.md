# Introduction

Calcite Components uses Sauce Labs' [Screener.io](http://screener.io) to capture visual states of our components in order to protect against visual regressions caused by code changes.  Calcite relies on Screener's Storybook integration to test visual states and it also provides a [Steps API](https://docs.saucelabs.com/visual/component-testing/storybook-interactions-testing/#steps-api) that allows interactions to be performed on the component rendered inside the story for the purposes of capturing other visual states of the component.

Calcite also provides some helpful utilities built on top of the Screener Steps API to make writing steps easier in `.storybook/helpers.ts` which will be explained in more detail below.

# Getting Started

When updating an existing component's story or adding a story for a new component, you can start with this boilerplate code that gets everything setup to use Storybook Steps with the Calcite helpers:

```
import { boolean } from "@storybook/addon-knobs";
import {
  Attribute,
  filterComponentAttributes,
  Attributes,
  createComponentHTML as create
} from "../../../.storybook/utils";
import readme from "./readme.md";
import { html } from "../../tests/utils";
import { createSteps, stepStory } from "../../../.storybook/helpers";

export default {
  title: "Components/Component",
  parameters: {
    notes: readme
  }
};

const createAttributes: (options?: { exceptions: string[] }) =>
  Attributes = ({ exceptions } = { exceptions: [] }) => {
    return filterComponentAttributes(
      [
        {
          name: "property",
          commit(): Attribute {
            this.value = boolean("property", false);
            delete this.build;
            return this;
          }
        },
      ],
      exceptions
    );
  };

export const Default = stepStory(
  (): string => html`${create("calcite-component", createAttributes())}`,
  createSteps("calcite-component")
    .snapshot("Default")
);
```

Simply replacing the word "component" with the component's name and the word "property" with one of the component's boolean properties will get a basic story working.  This example sets up a `stepStory` with a single attribute knob and takes just a single default snapshot.

You won't need to export any additional items in the story file, as the `Default` named export will be able to handle all the steps and snapshots you would like to implement for the component via method chaining, which will be explained with further examples below.

# Screener Steps API

To actually add steps to the story, you can utilize the methods provided by [Screener's Steps API](https://docs.saucelabs.com/visual/component-testing/storybook-interactions-testing/#steps-api).  You chain these method calls together on the object returned from the `createSteps` utility to produce the desired results.

## `snapshot(name: string)`

This takes a visual snapshot and records the visual state in Screener's history so that each time this snapshot with this unique name is run, Screener will compare it to the most current approved version and alert you to any changes.  NOTE: the snapshot `name` must be unique to the `stepStory` instance otherwise Screener will just capture the one that appears last in the source order.  It is advised to choose a descriptive `name` to identify the visual state that is being captured.

## `executeScript(code: string)`

This executes custom JS code against the client browser the test is running in.  This is used alongside other Calcite Storybook utilities like `setTheme` and `setKnobs` which are documented in the "Calcite Screener Utilities" section below.

[To see the full list of Screener Steps API utilities that you can use, consult this page](https://docs.saucelabs.com/visual/component-testing/storybook-interactions-testing/#steps-api).

# Calcite Screener Utilities

## `stepStory((): string, createSteps(): Steps)`

This utility function takes in a `Story` and a set of `Steps` to execute on the `Story`.  You can use the `createSteps` utility method to generate the needed `Step`s to execute for the story as shown below.

## `createSteps(name: string)`

This very simple utility creates a new instance of `screener-storybook`'s `Steps` object and automatically waits for the provided element selector to hydrate before proceeding with the provided steps that are supplied as a chain of method calls.  The `createComponentHTML` method is another convenience method that generates the HTML for the story.  See above in the primary code example how to setup a `createAttributes` method to standardize the default attribute knobs you want to set for your story.

```
export const Default = stepStory(
  (): string => html`${createComponentHTML("calcite-component", createAttributes())}`,
  createSteps("calcite-component")
    .snapshot("Default")
  // ...add as many chained step method calls as appropriate here
);
```

## `setKnobs`

The `setKnobs` function is a convenience method that allows you to reset the Storybook's default state with the knob settings of your choosing.  You pass the results of calling `setKnobs` as a parameter to Screener's `executeScript` utility function and add it to the method chain on the `createSteps` instance like so:

```
.createSteps("calcite-component")
// ... other steps
.executeScript(
  setKnobs({
    story: "components-buttons-action--default",
    knobs: [
      { name: "active", value: "true" },
      { name: "icon", value: "beaker" },
      { name: "indicator", value: "true" }
    ]
  })
)
// ... perform some more steps if needed and take a snapshot with this new knob state
```

One thing to keep in mind with `setKnobs` is that it completely resets the page by changing the URL of the iframe in which the story is rendered inside, so it will forget any previous state from any steps that were declared before it is called.  This is handy because you can start the component over from scratch with a new set of defaults to take a snapshot from.

# Testing Story Steps

To test out your new story steps, you'll have to commit and push your changes to a branch with an open pull request and wait for the Screener build to process the results.  In the checks area of the Github pull request, click the details link on the Screener check to see the result and verify if your changes are producing the desired result.



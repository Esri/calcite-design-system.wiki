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

First we'll cover some of the basic utilities that comprise this setup:

# Calcite Screener Utilities

## `stepStory`

This utility function takes in a `Story` and a set of `Steps` to execute on the `Story`.  

## `createSteps`

This very simple utility creates a new instance of `screener-storybook`'s `Steps` object and automatically waits for the provided element selector to hydrate before proceeding with the provided steps that are supplied as a chain of method calls.

# Screener Steps API

To actually add steps to the story, you can utilize the methods provided by [Screener's Steps API](https://docs.saucelabs.com/visual/component-testing/storybook-interactions-testing/#steps-api).  You chain these method calls together on the object returned from the `createSteps` utility to produce the desired results.

## `snapshot(name: string)`

This takes a visual snapshot and records the visual state in Screener's history so that each time this snapshot with this unique name is run, Screener will compare it to the most current approved version and alert you to any changes.  NOTE: the snapshot `name` must be unique to the `stepStory` instance otherwise Screener will just capture the one that appears last in the source order.  It is advised to choose a descriptive `name` to identify the visual state that is being captured.

TODO: add more examples of steps methods here.

# Testing Story Steps

To test out your new story steps, you'll have to commit and push your changes to a branch with an open pull request and wait for the Screener build to process the results.  In the checks area of the Github pull request, click the details link on the Screener check to see the result and verify if your changes are producing the desired result.



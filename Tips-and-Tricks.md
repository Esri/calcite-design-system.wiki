---
tags: [tips, tricks, dev]
---

1. For faster CI test troubleshooting, temporarily narrow the `test.include` patterns in `packages/components/vite.config.ts` to the component you are investigating. This lets the existing CI jobs run the focused suites without changing their commands. Keep the browser and Node patterns separate:

   ```ts
   test: {
     // Keep the other test options unchanged.
     include: runBrowserTests
       ? ["**/<component>.browser.{e2e,spec}.?(c|m)[jt]s?(x)"]
       : ["**/<component>.{e2e,spec}.?(c|m)[jt]s?(x)"],
   }
   ```

   Replace `<component>` with the component name and confirm the patterns match the intended files. See the [original CI troubleshooting example](https://github.com/Esri/calcite-design-system/pull/10904/commits/53179ed08891867a0951202681b497ee2b69f703). [Restore the original configuration](https://github.com/Esri/calcite-design-system/pull/10904/commits/49ba00e42482639d798cd13c623d7de781a99436) after troubleshooting and before merging.

2. You can use [Chromatic's permalinks](https://www.chromatic.com/docs/permalinks/) to directly share your Storybook builds for wider testing.

3. To use `npm link` with our packages in Vite builds, add the following to `vite.config.ts`:

   ```ts
   optimizeDeps: {
     exclude: ["@esri/calcite-components"],
   }
   ```

   See <https://dev.to/hontas/using-vite-with-linked-dependencies-37n7>.

4. You can run tests within VS Code by using the preconfigured test runners. See the [launch configuration](https://github.com/Esri/calcite-design-system/blob/dev/.vscode/launch.json) and the [Run and Debug view documentation](https://code.visualstudio.com/docs/debugtest/debugging) for details.

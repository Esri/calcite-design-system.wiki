---
tags: [tips, tricks, dev]
---

# Tips

1. For speedier CI test troubleshooting, you can use the `testRegex` prop under `testing` in `stencil.config.ts` to only run a specific suite ([example](https://github.com/Esri/calcite-design-system/pull/7258/commits/6a3d52ba51228a03f50a760db9b9732fe727ab02)). Just remember to remove it at some point before merging. 😅
2. ~You can use Chromatic builds + online code editors (e.g., CodePen) for extra testing without having to update storybook stories or publish to NPM. Example: https://codepen.io/jcfranco/pen/RwYRyGW~ This is no longer possible with the latest Storybook + Vite build
3. To be able to use `npm link` our packages with vite builds, make sure to add the following to `vite.config.ts`:

    ```ts
    optimizeDeps: {
      exclude: ["@esri/calcite-components"]
    }
    ```

    see https://dev.to/hontas/using-vite-with-linked-dependencies-37n7
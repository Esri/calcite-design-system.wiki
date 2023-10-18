![status: draft](https://img.shields.io/badge/DRAFT-red)

# Setting up dev environment to debug in app frameworks

## Static (using `custom-elements` output-target)

### Steps

1. Install the application locally (e.g., see https://github.com/Esri/calcite-components-examples/ repo) 
2. In the `calcite-components` repo, run the build script (`npm run build`)
3. Use `npm link` to install a local version of `calcite-components` instead of the one from the NPM registry 
4. If the app has a dev script, run it, otherwise, run the app's build step
   
### Notes 

* It is recommended to use the browser's dev tools to inspect the code and set breakpoints  
* Depending on the app's dev/build script, you may need to rerun it to ensure the latest changes are picked up   
* These steps will not work for built apps running on the web (e.g., https://codesandbox.io/)

## Lazy-loaded (using the `dist` output-target)

### Prerequisites

Note, that this workflow requires you to have a local web server running

One suggestion is to use https://caddyserver.com/

Once installed, you can create a `Caddyfile` at the root of your repositories with the following configuration:

```
localhost

encode zstd gzip
templates
file_server browse
tls internal
```

then run `caddy run`

You should now be able to reference the contents of the repositories through localhost. For example,

```html
<link rel="stylesheet" href="https://localhost/dist/calcite/calcite.esm.js" />
<script src="https://localhost/dist/calcite/calcite.css" type=module></script>
```

### Steps

1. In the `calcite-components` repo, run the dev server (`npm start`)
2. Update the app's reference to the component JS and CSS files to point to your local build (see prerequisites)
3. Load the app and it should now reference the debug build

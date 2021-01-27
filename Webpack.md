# Webpack For React

## Install Dependencies
1. Webpack: `npm i webpack webpack-cli --save-dev`
2. Babel: `npm i @babel/core @babel/preset-env @babel/preset-react babel-loader --save-dev`
3. Webpack Dev Server: `npm i webpack-dev-server --save-dev`
4. MiniCssExtractPlugin: `npm i mini-css-extract-plugin css-loader --save-dev`
5. PostCSS: `npm i postcss-loader --save-dev`
6. AutoPrefixer: `npm install autoprefixer --save-dev`
7. ESLint: `npm i eslint-loader babel-eslint --save-dev`
    - `npx install-peerdeps --dev eslint-config-airbnb`

## `Webpack.config.js` Options:
1. `entry`: React app entry point (`./src/index.js`)
2. `output`: 
    - `path`: The location to export
    - `filename`: Exported bundles name
3. `module`: A array of `rules`
    - `rules`: that test files to choose if a webpack loader is needed
        - `test`: Each `rule` can have a `test` to test if file should be acted upon by webpack
        - `include`: path of dir to include
        - `use`: The loader to use
        - `exclude`: dir to not include (`node_modules`)
4. `devServer`: The webpack-dev-server
    - `contentBase`: The path to the output dir (`dist`)
    - `open`: Tells the dev server to open a browser window for the app
    - `clientLogLevel`: Whether all server requests and long pull requests will be logged to the console 
    - `port`: The port to run the server on
    - `hot`: Whether HMR is enabled
5. `plugins`: The plugins added to the app

## Webpack Dev Server Adding Hot Module Replacement (HMR)
Add `if (module.hot) module.hot.accept()` to `src/index.js`

## Update `index.html`:
in the `<body>` tag add `<script src="./bundle.js" async defer></script>`

## Check Webpack Build:
`npx webpack --config webpack.config.js`
Returns:
```
Version: webpack 4.43.0
Time: 206ms
Built at: 06/08/2020 9:46:29 PM
Asset       Size  Chunks             Chunk Names
bundle.js  959 bytes       0  [emitted]  main
Entrypoint main = bundle.js
[0] ./src/index.js 45 bytes {0} [built]
```
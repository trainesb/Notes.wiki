# Webpack For React

## Install Dependencies
`npm i webpack webpack-cli`

## `Webpack.config.js` Options:
1. `entry`: React app entry point (`./src/index.js`)
2. `output`: 
    - `path`: The location to export
    - `filename`: Exported bundles name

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
In order to load `node_modules/wcjs-prebuilt/bin/WebChimera.js.node`, you’ll need [Webpack’s `node-loader`](https://github.com/webpack/node-loader) – possibly [this fork](https://github.com/joerick/node-loader) until the relevant pull request is merged.

Add the loader to your Webpack config. Also, Webpack can’t handle binary executable files, so you’ll need to add the WebChimera libraries to the config’s `externals` section.

## `webpack.config.js`
```javascript
export default {
    module: {
        loaders: [
            {
                test: /\.node$/,
                loader: 'node-loader'
            }
        ]
    },
    externals: {
        'wcjs-player': 'commonjs wcjs-player',
        'wcjs-prebuilt': 'commonjs wcjs-prebuilt'
    }
}
```

Also make sure to add the `wcjs-prebuilt` section to `package.json` before running `npm install`;

## `package.json`
```json
{
  "devDependencies": {
    "node-loader": "github:joerick/node-loader"
  },
  "wcjs-prebuilt": {
    "runtime": "electron",
    "runtimeVersion": "v1.3.3",
    "version": "v0.2.6"
  }
}

```

---
[Hein Haraldson](https://github.com/Haraldson)
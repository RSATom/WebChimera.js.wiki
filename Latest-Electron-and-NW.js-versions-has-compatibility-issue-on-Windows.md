### Short version
`libvlc` can't find plugins when `WebChimera.js` using with latest `Electron`/`NW.js`

*Possible workarounds:*

1. place path to `libvlc.dll` to `PATH` env variable (but you should not have `libvlc.dll` near the `WebChimera.js.node` file then)
2. set `VLC_PLUGIN_PATH` environment variable before `Electron`/`NW.js` launch. For example inside .bat/.cmd file
3. in `Electron` set `VLC_PLUGIN_PATH` environment variable via JS before main window load:
```
process.env['VLC_PLUGIN_PATH'] = path.join(__dirname, 'node_modules/webchimera.js/plugins')
```

### Long version
* `Electron`: https://github.com/RSATom/WebChimera.js/issues/59
* `NW.js`: https://github.com/RSATom/WebChimera.js/issues/73
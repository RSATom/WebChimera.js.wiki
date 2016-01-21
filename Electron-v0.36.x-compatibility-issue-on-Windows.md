### Short version
`libvlc` can't find plugins when `WebChimera.js` using with Electron `v0.36.x`

*Possible workarounds:*

1. place path to `libvlc.dll` to `PATH` env variable (but you should not have libvlc.dll near the `WebChimera.js.node` file then)
2. set `VLC_PLUGIN_PATH` environment variable before `Electron` launch. For example inside .bat/.cmd file.

### Long version
https://github.com/RSATom/WebChimera.js/issues/59
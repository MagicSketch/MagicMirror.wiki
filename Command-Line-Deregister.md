For some reasons if you're experiencing crash and couldn't fire up the license info box, please deregister using the command line and re-enter your license key again.

1) Go to Plugins > Custom Plugin... menu

![](http://cl.ly/3w0d2F090p0T/custom-plugin.png)

2) Enter this code into the code area

![](http://cl.ly/0i360k2e3p13/script.png)

```javascript
@import 'MagicMirror2.sketchplugin/Contents/Sketch/main.js'
var mirror = initialize(context)
mirror.deregister()
mirror.licenseInfo()
```

3) Press Run and you should see the license info box to re-register.

![](http://cl.ly/0M1D3B0S0C1z/license-info.png)


--
If you're seeing something like this:

![](http://cl.ly/3c1e1b3c1H21/error.png)

Please uninstall from Sketch Toolbox and redownload the plugin from [homepage](http://magicmirror.design) and try again.

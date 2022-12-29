Each Unreal plugin has a description file with the suffix .uplugin. If you want to set a plugin to take effect for all projects, you can modify this file to achieve the goal.  
For marketplace plugins, this file can be found under
```
C:\Program Files\Epic Games\UE_[Version num.]\Engine\Plugins\Marketplace\[Plugin name]
```

This is a json file that can be opened with any text editor.  
Add this code
```json
"EnabledByDefault" : true,
```
to the first level of brackets above 
```json
"Installed" : true,
```
And change "Installed": true to false.
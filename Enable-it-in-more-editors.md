The tested editors are already enabled by default. If you want to support more editors, please turn on "Auto Detect Graph Editor" under "Editor Preferences/Graph Formatter" settings. When you first open the editor you want to enable, if it can find the "SGraphEditor", it will be automatically added to the "Supported Asset Types" list and will be enabled when you open it for the second time. The auto detect operation will slightly slow down the speed of opening editor, please disable it when you don't need it.

![image](https://user-images.githubusercontent.com/49013103/209867457-24047d1b-0705-40fc-a666-4a648c38c0da.png)


If it cannot be detected automatically, you can also manually add to this list.
The name can be found from the Output log window after you open the Editor.  
For example, the WidgetBlueprint cannot be found through the above methods.

![image](https://user-images.githubusercontent.com/49013103/209868149-035f14b4-6b1d-4ce2-b0ee-798e94187246.png)

Open the Output log window and search for "LogGraphFormatter: AssetEditorOpened" find the last name and add it to the "Supported Asset Types" list under "Editor Preferences/Graph Formatter".

I will slightly reduce the speed of opening 
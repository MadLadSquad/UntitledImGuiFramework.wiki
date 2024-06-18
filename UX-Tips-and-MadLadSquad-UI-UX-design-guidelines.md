This page contains some design guidelines when creating the user interfaces for MadLadSquad applications + 
tips that can help you in designing your own UIs

## Yes/No boxes
At some point, you'll encounter the issue of creating your own popup that ask a yes/no question to the user. 
Here is an example:

<img style="width: initial; height: initial;" src="https://user-images.githubusercontent.com/40400590/227786228-774bfdd4-70e7-4c00-a885-bcab046964fd.png"/>

What's the issue? Depending on what platform the user is using the application on, they might click the wrong button. 
That's because most users automatically scroll and don't really read the text on buttons. 
This is mainly an issue on desktop platforms because Windows uses `OK-Cancel` while macOS uses `Cancel-OK`.

**Important: Currently, the UntitledImGuiFramework is not supported on macOS!**

Generally, you should follow the platform's guidelines. On Linux, you should use `OK-Cancel` since most users come from 
a Windows environment.

Additionally, it may help that you highlight the most common, destructive or important action in some way. 
This makes our original prompt:

<img style="width: initial; height: initial;" src="https://user-images.githubusercontent.com/40400590/227786228-774bfdd4-70e7-4c00-a885-bcab046964fd.png"/>

into this:

<img style="width: initial; height: initial;" src="https://user-images.githubusercontent.com/40400590/227786953-adb7ca90-6056-44de-92ff-ed37c2e67287.png"/>

## Method 1:

Download the latest `moonlight-chrome.crx` from [realeses](https://github.com/moonlight-stream/moonlight-chrome/releases).   
Open `chrome://extensions/` Make sure `Developer Mode` is on.   
Drag, and drop the `moonlight-chrome.crx` file you downloaded before.   
Into the extensions page. It should now install.   

Note: This method might not work for some because of how strict   
Google is with none-chrome-store extensions.   
So if you can’t download the crx file or drag & drop to install. See [method 2](https://github.com/Jorys-Paulin/moonlight-chrome/wiki/Download-&-Installing#method-2).   

## Method 2:

Download the latest `Source code (zip)` from [realeses](https://github.com/moonlight-stream/moonlight-chrome/releases). (*This does not work*)   
Extract it, and move the contents somewhere you’ll remember, and _not move around_.   
(Something like `C:\Unpacked Chrome Extensions\Moonlight-chrome` for example)   

Go to `chrome://extensions/`   
Make sure `Developer Mode` is on, and click `Load unpacked extension...`   
Then find, and select the `Moonlight-chrome` folder you moved.   
(Like the example above `C:\Unpacked Chrome Extensions\Moonlight-chrome`)   

You should now see `Moonlight Game Streaming` Enable it if it isn’t already.   
Now you can run it by clicking the blue `Launch` text under the name, and description.   
You can also make a shortcut by clicking `Details` Then `Create shortcuts...`   
You can also run it from an [app launcher](https://chrome.google.com/webstore/detail/apps-launcher/ijmgkhchjindcjamnckoiahagecjnkdc).   

Chrome might popup with a warning every time you start it up now. Saying something like:   
`Disable developer mode extensions`   
```Extentions running in a developer mode can harm your computer.
If you're not a developer, you should disable these extensions running in developer mode to stay safe.
```
`Disable` `Cancel`   
`Learn more`   
Just press `Cancel` to continue without disabling Moonlght.   
If you don't want this popup every time you launch Chrome:   
[Here](https://stackoverflow.com/a/30361260)'s a script that will disable it when run as admin while Chrome is closed.   
Note: The popup will return when Chrome updates.   
So you might wanna keep the file or get it again.   
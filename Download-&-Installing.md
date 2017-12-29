## Method 1:

1. Download the latest `moonlight-chrome.crx` from [realeses](https://github.com/moonlight-stream/moonlight-chrome/releases).   
2. Open up `chrome://extensions/`Make sure `Developer Mode` is on.   
3. Drag, and drop the `moonlight-chrome.crx` file you downloaded before.   
4. Into the extensions page. It should now install.   

Note: This method might not work for some because of how strict   
Google is with none-chrome-store extensions.   
So if you can’t download the crx file or drag & drop to install. See [method 2](https://github.com/Jorys-Paulin/moonlight-chrome/wiki/Download-&-Installing#method-2).   

## Method 2:

~~Download the latest `Source code (zip)` from [realeses](https://github.com/moonlight-stream/moonlight-chrome/releases).~~   
(*This does not work. Look at the end of [#builds](https://github.com/Jorys-Paulin/moonlight-chrome/wiki/Download-&-Installing#build)*)      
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

# Build

Make a folder in `C:\` Call it "SDKs and Languages" (This is where all the things will be kept.   
Guide will use that. But you _can_ change the name/location.) Download, and put these things there:   
[Chrome Native Client SDK (NaCl SDK)](https://developer.chrome.com/native-client/sdk/download), [git-scm](https://git-scm.com/downloadsand), [Emscripten SDK](http://kripken.github.io/emscripten-site/docs/getting_started/downloads.html), and [Python 2.7(.13)](https://www.python.org/downloads/release/python-2713/).   
If not already installed. Extract `nacl_sdk` inside "SDKs and Languages", and delete the zip   
Start installing Python. Then make sure Python is in the PATH Environment Variables   
[Add/Edit Environment Variables](http://pythoncentral.io/add-python-to-path-python-is-not-recognized-as-an-internal-or-external-command/): System > Advanced system settings > Environment Variables.     
Check if Python is in the PATH variable. Else you want to edit, and _add_ Python to the PATH variable.  
`;C:\SDKs and Languages\Python27` to the end of that string.   
Like: `C:\p\a\t\h;C:\ProgramData\Oracle\Java\javapath;C:\SDKs and Languages\Python27`   
While inside the "SDKs and Languages" folder. Right-click. Then click, and open "Git Bash Here"   
Type `git clone git@github.com:google/pepper.js.git` and let it finish.   
Go into your "SDKs and Languages/nacl_sdk/pepper_*" folder, and copy your location   
Add a new Environment Variable with the name `NACL_SDK_ROOT`   
And then paste the path you copied before as the value.   
Like: `C:\SDKs and Languages\nacl_sdk\pepper_49`   
Go to "SDKs and Languages" and open "Git Bash Here" again.   
`git clone https://github.com/moonlight-stream/moonlight-chrome.git`   
Let it finish. Now go into the new moonlight-chrome folder, and open Git Bash there.   
If you ever wanna update moonlight-chrome. Type: `git pull`   
Finally do `git submodule update --init --recursive`   
Run the "make.bat" file, and you should be done.   
Just set "C:\SDKs and Languages\moonlight-chrome" as an unpacked extension.   
   
Some finished builds [here](https://mega.nz/#F!fQ8kSAzL!b_QgzOeVxFFmhBleEZ4REg). Other useful stuff is in there as well. (Right-click file, and download)   
Such as a bat file that opens all the needed ports in your Firewall. (Run as admin)   
A bat file that disables the Chrome extension dev warning. (Run as admin when Chrome is clossed)
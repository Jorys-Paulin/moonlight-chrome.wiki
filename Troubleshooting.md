## Chrome Troubleshooting:

- Make sure Chrome is up to date: `chrome://settings/help`   
- Check if Video Decoding, and WebGL are supported or enabled: `chrome://gpu`
- Make sure you disabled HDR on your client (`chrome://flags/#enable-hdr` flag, see [#292](https://github.com/moonlight-stream/moonlight-chrome/issues/292))

## GeForce Experience Troubleshooting:

- Make sure GeForce Experience, and video drivers are up to date.   
- Make sure GameStream is on in GeForce Experience:   
`GeForce Experience > Settings > wait for left tabs to load > Shield > GameStream > On (Green)`  
- Check if anything shows up when you go to `<geforce-pc-ip>:47989/serverinfo`   
if something does show up you should be fine.   
- If `nvstreamer.exe` is running. Try ending it with taskmanager.   
Then disable, and re-enable GameStream from within GeForce Experience.   

## Moonlight Troubleshooting:

[Read the Chrome App Logs](https://github.com/moonlight-stream/moonlight-chrome/wiki#reading-the-chrome-app-logs)   

[Delete stored parings](https://github.com/moonlight-stream/moonlight-chrome/wiki#deleting-all-stored-pairings)   

## Potforward & Troubleshooting:

Portforward these ports through your router/modem for your hosting PC.   
TCP: ``35043,47984,47989,47991,47995-47996,48010`` UDP: ``7,9,47989,47992,47998-48000,48010``   

## Firewall & Troubleshooting:

Allow all the ports through your hosting PC's firewall.   
This can be edited manually. But here is a script that will do it for you.   
Just copy it, and paste it into a txt file.   
Then rename the file extension to a bat file, and run it as admin.   

```bat
@echo off

cd /d "%~dp0"

echo Running Open GameStream Ports - ALL script.

set LOGFILE=Open_GameStream_Ports-ALL-Batch.log

call :LOG > %LOGFILE%

exit

:LOG

@echo on
set PORT_TCP_IN=7,9,7777,35043,47984,47989,47991,47995-47996,48010
set PORT_TCP_OUT=7,9,7777,35043,47984,47989,47991,47995-47996,48010
set PORT_UDP_IN=7,9,7777,47989,47992,47998-48000,48010
set PORT_UDP_OUT=7,9,7777,47989,47992,47998-48000,48010
set RULE_NAME_TCP_IN="_Open GameStream Ports - TCP in"
set RULE_NAME_TCP_OUT="_Open GameStream Ports - TCP out"
set RULE_NAME_UDP_IN="_Open GameStream Ports - UDP in"
set RULE_NAME_UDP_OUT="_Open GameStream Ports - UDP out"

netsh advfirewall firewall show rule name=%RULE_NAME_TCP_IN% >nul
if not ERRORLEVEL 1 (
    rem Rule %RULE_NAME_TCP_IN% already exists.
    echo Hey, you already got a rule by that name, you cannot put another one in!
) else (
    echo Rule %RULE_NAME_TCP_IN% does not exist. Creating...
    netsh advfirewall firewall add rule name=%RULE_NAME_TCP_IN% dir=in action=ALLOW protocol=TCP localport=%PORT_TCP_IN% description=%RULE_NAME_TCP_IN%_%PORT_TCP_IN%
)

netsh advfirewall firewall show rule name=%RULE_NAME_TCP_OUT% >nul
if not ERRORLEVEL 1 (
    rem Rule %RULE_NAME_TCP_OUT% already exists.
    echo Hey, you already got a rule by that name, you cannot put another one in!
) else (
    echo Rule %RULE_NAME_TCP_OUT% does not exist. Creating...
    netsh advfirewall firewall add rule name=%RULE_NAME_TCP_OUT% dir=out action=ALLOW protocol=TCP localport=%PORT_TCP_OUT% description=%RULE_NAME_TCP_OUT%_%PORT_TCP_OUT%
)

netsh advfirewall firewall show rule name=%RULE_NAME_UDP_IN% >nul
if not ERRORLEVEL 1 (
    rem Rule %RULE_NAME_UDP_IN% already exists.
    echo Hey, you already got a rule by that name, you cannot put another one in!
) else (
    echo Rule %RULE_NAME_UDP_IN% does not exist. Creating...
    netsh advfirewall firewall add rule name=%RULE_NAME_UDP_IN% dir=in action=ALLOW protocol=UDP localport=%PORT_UDP_IN% description=%RULE_NAME_UDP_IN%_%PORT_UDP_IN%
)

netsh advfirewall firewall show rule name=%RULE_NAME_UDP_OUT% >nul
if not ERRORLEVEL 1 (
    rem Rule %RULE_NAME_UDP_OUT% already exists.
    echo Hey, you already got a rule by that name, you cannot put another one in!
) else (
    echo Rule %RULE_NAME_UDP_OUT% does not exist. Creating...
    netsh advfirewall firewall add rule name=%RULE_NAME_UDP_OUT% dir=out action=ALLOW protocol=UDP localport=%PORT_UDP_OUT% description=%RULE_NAME_UDP_OUT%_%PORT_UDP_OUT%
)
exit
```

# Reporting Issues:

If you still got problems after troubleshooting please give us your PC(s) specs,   
and all the info from your troubleshooting. 

# Accessing the console
To enable debugging of packed apps (like the release `.crx` for Moonlight), head over to `chrome://flags`, and enable `Debugging for packed apps`.

After restarting Chrome, you should be able to `Right Click -> Inspect` in the Moonlight app.

> It may be helpful to take Moonlight out of fullscreen by clicking somewhere on the app and hitting `ESC`.

The Javascript console will appear in the bottom pane, or as a tab along the top. Moonlight writes all its log messages to this console.

# Saving the logs as a file
- You can save the console's log by `Right Click`-ing inside the console window and select `Save As`
- You can drop the log file when opening an issue
- For short logs, consider using code quotes (\`your code here\`) inside the Github editor
> When sharing your logs, don't forget to **blank your private IPs**!
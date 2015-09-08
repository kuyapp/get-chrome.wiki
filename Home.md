@echo off
start "chrome" "%~dp0Chrome-Bin\chrome.exe" --no-first-run --disable-plugins-discovery --extra-plugin-dir="%~dp0Plugins" --User-data-dir="%~dp0Data" --disk-cache-dir="%USERPROFILE%\ChromeCache" --disable-directwrite-for-ui
@echo on
# prep4up
Python macro script to upload the latest screenshot of a game on Steam.

## Usage
1. Open the Steam desktop client.
2. Run the script from the command line, providing the name of the game as a parameter. Example:
- `cd "C:\Users\Guest\Documents\YourScriptDir"`
- `python prep4up.py "Command & Conquer"`
3. Maximise Steam.
4. The script will navigate to the Steam Screenshot Manager automatically.

Important: The x/y coordinates in the script are based on a screen resolution of 1920x1080. Although a function has been implemented to scale this reference resolution to different screen sizes, coordinates remain highly sensitive to even the slightest deviation. To determine the correct coordinates for the click events, the tool [MouseInfo](https://mouseinfo.readthedocs.io/en/latest/) is recommended. 
It may also be necessary to adjust the pauses between the individual steps, as slower systems may not have the required element ready to be clicked in time. Depending on the number of screenshots, the loading time of the screenshot manager can vary significantly.

The script assumes the following: 
1. Steam has been freshly launched and is maximised.
2. When the Screenshot Manager was last used, its window was maximised. (If not, remove the "#" comments to activate step 3 and adjust the coordinates to the upper edge of the window.)
3. The screenshot manager is not open.
4. The most recent screenshot is available locally in the screenshot folder, but has not yet been uploaded.

## Requirements
- [Python](https://www.python.org) 3.10 or newer
- [pyautogui](https://pyautogui.readthedocs.io/en/latest/) (the script will automatically install it if missing)
- [Steam client](https://store.steampowered.com/about/)

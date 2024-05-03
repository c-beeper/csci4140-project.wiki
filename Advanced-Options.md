Here are some advanced options for experts of RPG Maker MV.

For beginners, see [Quick Start](https://github.com/c-beeper/csci4140-project/wiki/Quick-Start).

For detailed description of parameters and commands, see Documentation (not finished).

## Prepare Your Own Images

The images used for demonstration are directly taken from RPG Maker MV's default images. However, you are encouraged to prepare your own images for your own game.

The images of the buildings should be in the same size and format of the character images. Each `.png` file should has size 576x384 and contain images of 8 buildings. It is recommended that the filename of them start with "!", as this indicates non-character in RPG Maker.

The image of each building is 48x48. You should copy the exact same image for 12 times (4 rows x 3 columns) in the corresponding area of the `.png` file. This is to ensure that the image of the building stays the same no matter which direction it is facing.

You can also replace the cursor of building selection mode with your own 48x48 image by changing the `SimGameSpecial.png` file. However, remember to keep the filename as the plugin only recognizes this name.

## Change the Languages

You may want to change the languages of some sentences in the user interface of this plugin.

The UI of the building shop follows directly from the UI of normal shops in RPG Maker. If you want to change languages of this UI, you should change that of the default shopping UI.

To change other sentences of this plugin, open the source code `SimulationGame.js` and locate the variable `SimGamePlugin.Params.Languages` (it should appear in the first few lines below the big block of comments), and change that variable accordingly.

## Edit the Plugin

You can edit the plugin freely as long as it is under the liscence.

I would not give tutorials on plugin development as I am also a beginner of this.
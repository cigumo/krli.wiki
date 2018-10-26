# Enabling the console
A way to see the errors caused just before a blue screen occurs, you have to enable the game console. 

On Steam, do this: 
- Right click on the game name on Steam and select "Properties".
- Click "SET LAUNCH OPTIONS..."
- Enter this text: --console
- Click "OK"
- Now play the game as always. 

## Once the game crashes with a blue screen do this: 
- take a snapshot of the blue screen
- take a snapshot of the black console text
- send them both to us [via email]((mailto:support@ironhidegames.com)

# Enabling an error log
We might ask you for an error log, which will show us more details preceding the crash. 

On Steam, do this: 
- Right click on the game name on Steam and select "Properties".
- Click "SET LAUNCH OPTIONS..."
- Enter this text: --console -log_level 4 -log_file ./kro_log.txt
- Click "OK"
- Now play the game as always. 

## A. When the game crashes with a blue screen do this:
- take a snapshot of the blue game window
- take a snapshot of the black console text
- *close the game window*
- *after closing the game window* copy the kro_log.txt file from your [save games dir](https://love2d.org/wiki/love.filesystem).
- send the snapshots and the file to us [via email](mailto:support@ironhidegames.com). 

## B. If an error occurs that does not produce a crash (eg. a soldier freezes or something similar) do this
- pause the game immediately
- *close the game window*
- *after closing the game window* copy the kro_log.txt file from your [save games dir](https://love2d.org/wiki/love.filesystem).
- send us the file [via email](mailto:support@ironhidegames.com).


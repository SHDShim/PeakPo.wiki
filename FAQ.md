### PeakPo does not remember the changes in background ROI in the process tab when I open a new base pattern.  Can I fix this?

`PeakPo` works faster because it saves temporary files and use it if you have the `Use for background subtraction` checkbox in the `Temporary files` box in the `Process` tab checked.

You want to uncheck the box if you want to change your background.  Once you go through entire dataset without the box checked, you can check the box back.

A simpler way is to delete the `temporary_pkpo` folder in your data folder.
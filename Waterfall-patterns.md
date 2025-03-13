<img src="https://www.dropbox.com/scl/fi/bl2l1e24lq31b1l3bsgcb/Waterfall.png?rlkey=8sl51hfiyvakfgyjp9pss1zfb&raw=1" width=900>

Often, you need to compare your base pattern with other diffraction patterns. For example, you may want to compare how diffraction patterns change before and after heating, or compare patterns obtained over a narrow azimuthal angle range.

`PeakPo` allows you to plot your base pattern alongside other diffraction patterns. These functions are available in the **Waterfall** tab.

<img src="https://www.dropbox.com/scl/fi/4tt9lotj5u3ny1vuz6u1b/Waterfall_menu.png?rlkey=x1za4wxicclx09354lzwy3obp&raw=1" width=500>

## Adding Waterfall Patterns

Click the `+` button in the **Selected** box of the **Waterfall** tab. A pop-up window will appear, allowing you to choose `chi` files to add to the waterfall plot.

**It is highly recommended to store the `chi` files for the waterfall in the same directory as the base pattern.** This is especially important if you plan to share your analysis with others, such as when sharing `dpp` or `ppss` files.

## Editing Your Waterfall List

Other buttons in the **Selected** box allow you to modify the list displayed in the Excel-style box in the **Waterfall** tab. You can remove, move up, or move down a diffraction file in the list. To perform these actions, first highlight the row you want to edit.

The Excel-style list also lets you change the colors of individual waterfall patterns and their X-ray energies. The checkboxes in the list enable you to show or hide individual diffraction patterns.

In the **All items** box, the `[X]` (check) and `[ ]` (uncheck) options allow you to select or deselect all waterfall files in the list at once.

## Cleaning Up Your List

To clear the current waterfall list, press the `Clear` button.

## Controlling the Gap Between Patterns

The horizontal slider in the **View** box of the **Waterfall** tab adjusts the gap between the patterns in the waterfall plot.

## Making a Pattern in the Waterfall the Base Pattern

Sometimes, it’s useful to swap one of the patterns in the waterfall with the base pattern. This is especially helpful if you want to quickly check the **cake** image of a waterfall pattern. To do this, first highlight the waterfall pattern you want to use as the base pattern, then press the `Set as base ptn` button. This will swap the highlighted waterfall pattern with your current base pattern.

## Waterfall of Diffraction Patterns with Different X-ray Energies

When creating a waterfall plot from diffraction patterns measured with different X-ray energies, it’s useful to convert all the patterns to the same energy. You can do this by checking the `Convert to base pattern wavelength` checkbox in the **View** box.

## Normalizing Diffraction Intensities of Waterfall Patterns

If the diffraction patterns in the waterfall have significantly different intensity scales, it may be helpful to normalize the intensities so that they can be compared on the same scale. To do this, check the `Intensity normalization` checkbox.

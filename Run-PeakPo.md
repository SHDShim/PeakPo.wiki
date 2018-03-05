## Activate PeakPo environment

1. Open `Terminal.app` or `Anaconda Prompt`.

2. Activate the `py36pkpo` environment.

    For Mac and Linux:

    ```
    source activate py36pkpo
    ```

    For Windows:

    ```
    activate py36pkpo
    ```

## Run PeakPo

1. Change directory to the `peakpo` folder.  If you installed `PeakPo` in `/MyFolder/PeakPo-7.7.16/`, for example, navigate to the folder and then find subfolder `peakpo` in `Terminal.app` or `Anaconda Prompt`.  In other words, you should be in `/MyFolder/PeakPo-7.7.16/peakpo/`.

2. Run:

    ```
    python -m peakpo
    ```

    In a very rare case, you might have to do `sudo`:

    ```
    sudo python -m peakpo
    ```

## Run differently (for Mac users)

1. Find the `peakpo.command` file in the `PeakPo-v7` folder, and copy and paste the file in your applications folder.

2. Open the `peakpo.command` file in a text editor and check if the paths in the file matches with your folder structures. 

3. Double click the file and you will see `PeakPo` running.

4. If step 3 does not work, it is likely because you do not have permission to execute the `peakpo.command` file.  Open a terminal and go to `applications` folder and run the command below:

    ```
    $ chmod +ux peakpo.command
    ```

Now try step 3 again.  It should work.

The `peakpo.command` file assumes that you have `PeakPo` in `~/Python/PeakPo-v7/peakpo`.  If not, you should either move `PeakPo` in the same path or you should modify the second line of the `peakpo.command` script.
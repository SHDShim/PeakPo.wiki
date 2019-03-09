## Activate PeakPo environment

1. Open `Terminal.app` or `Anaconda Prompt`.

2. Activate the environment for PeakPo:

    ```
    conda activate [peakpo_environment]
    ```

## Run PeakPo

1. Go to the `peakpo` folder.  

    ```
    cd [peakpo_folder]/peakpo
    ```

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

2. Open the `peakpo.command` file in a text editor and type the following three lines.

    ```
    conda activate [peakpo_environment]
    cd [peakpo_folder]/peakpo
    python -m peakpo
    ```

3. Double click the file and you will see `PeakPo` running.

4. If step 3 does not work, it is likely because you do not have permission to execute the `peakpo.command` file.  Open a terminal and go to `applications` folder and run the command below:

    ```
    chmod +ux peakpo.command
    ```

Now try step 3 again.  It should work.
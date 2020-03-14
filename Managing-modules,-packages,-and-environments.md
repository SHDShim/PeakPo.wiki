A few useful commands for customization.

#### For quick check of version numbers of a package (in this example, for dill) in your conda environment.

```
conda list dill
```

#### To see a list of modules installed in your conda environment.

```
conda list
```

or

```
pip freeze
```

Note that `conda list` also shows modules installed with `pip`.

#### To install a specific version of a module

```
pip install [your_package]==0.10.10 --user
```

or

```
conda install [your_package]=0.10.10
``` 

#### To remove a package

```
conda remove [package_name]
```

or 

```
pip uninstall [package_name]
```

#### Create an environment from a `yml` file

```
conda env create -f [file_name].yml
```

#### Create a `yml` file from current environment for duplicating environment setup

```
conda env export --no-builds > [file_name].yml
```

#### Remove an environment

```
conda remove --name [env_name] --all
```

You may edit environment.yml file to change name of the environment and the version restrictions for modules.

#### Force pip install

```
pip install [packagename] --upgrade --no-deps --force-reinstall --user
```

#### Force recompile pip

```
pip install [packagename] --user --force-reinstall --ignore-installed --no-binary :all: 
```

### How to add/remove a kernel in Jupyter from a conda environment

#### How to add a kernel

```
source activate myenv
python -m ipykernel install --user --name myenv --display-name "Python (myenv)"
```

Source: https://stackoverflow.com/questions/39604271/conda-environments-not-showing-up-in-jupyter-notebook?rq=1

#### How to remove a kernel

```
jupyter kernelspec uninstall <unwanted-kernel-name>
```

#### How to list kernels

```
jupyter kernelspec list
```
### We anticipate releasing 7.5.0 early in the week of Feb 18

## `conda` users

1. Create a new environment (just in case so goes badly wrong): 

    `conda create -n vp750beta1 -c vpython -c vpython/label/pre-release vpython=7.5.0beta1 notebook jupyterlab spyder nodejs`

2. Activate the new environment:

    `conda activate vp750beta1`

3. If you want to try out jupyter lab:

    `jupyter labextension install vpython   # only if trying jupyter lab`

4. Try it out in spyder, in a terminal or a notebook, or however you normally vpython.

5. Leave the environment you created when you are done experimenting:

    `conda deactivate`

Optional: you can delete the environment if you do not want to keep it around with: `conda remove --all -n vp750beta1`

### Please let us know whether the release worked for you by adding a comment at https://github.com/BruceSherwood/vpython-jupyter/issues/124


## `pip` users

You can install the pre-release version using pip if you include the `--pre` flag (e.g. `pip install --pre vpython`). You should create a virtual environment to try the pre-release out...there appear to be several non-conda ways of doing that.
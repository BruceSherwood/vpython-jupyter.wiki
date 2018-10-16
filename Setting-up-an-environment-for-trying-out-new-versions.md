**The instructions here assume you are using conda.** Instructions based on `pipenv` or `virtualenv` would be great to have -- consider adding them!

Creating an environment is essentially a creating copy of your python installation that you will use for some purpose, like testing vpython. Testing out new code in a separate, dedicated environment ensures you do not accidentally mess up the python you work in day-to-day. 

1. Create a new environment with all of the dependencies of vpython (but vpython itself) installed. In this example the environment is named `vpython-dev` but you can call it anything you want: 

    `conda create --channel vpython --name vpython-dev --only-deps python=3.6 vpython`

1. Activate that new environment; that means you are temporarily switching the python you are using to the python in the new environment (again, the example assumes the environment name is `vpython-dev` but you can call it anything):

    `conda activate vpython-dev`

1. Install one more package in this environment (it is used in building vpython):

    ` conda install cython`

1. Get a copy of the current vpython code from github. If you use git a lot you probably already have a way of doing that. If you don't use git much, grab a zip of the latest from this link and extract/unzip it: https://github.com/BruceSherwood/vpython-jupyter/archive/master.zip

1. Go to the directory in which the vpython code is and install the latest version in your new environment by typing: 

    `python setup.py develop`

1. If you want to try specific version of `vpython` dependencies (like IPython or ipykernel) install the versions you want like this (replace `7` and `4` with the versions you want):

    `conda install ipython=7 ipykernel=4`

1. If you want to try vpython with jupyter lab also install that...

    `conda install jupyterlab nodejs`

1. ...and then install the vpython jupyter labextension (if the command fails try going up a directory):

    ` jupyter labextension install vpython`

1. Try out vpython!

1. When you are done in this test environment for now, this command will get you back to your usual python (a new terminal/command prompt also opens with your usual python, not this special environment):

    `conda deactivate`

1. If you want to go back into the environment later, do this (using the name you chose if it is different than `vpython-dev`:

    `conda activate vpython-dev`

1. You can get a list of all of your environments with:

    `conda info -e`

1. Finally, to delete the environment (and it is completely fine to treat these environments as though they are disposable) you can do this. It will not affect the copy of the vpython code that you have, only this environment you made:

    `conda remove --name vpython-dev --all --yes`



This page is intended to be be followed for clusters without internet connection --i.e. there is no way to install Python requirements through `pip`.

That is the typical scenario for Mare Nostrum and other BSC clusters.

Downloading dependencies
========================

There is a folder [Environment/MareNostrum/InstallationUtils] in which a script can be used to download all the packages:

    ./download_packages.sh

This will create a `packages` folder with all the Python wheel distributions and also source tarballs.

At the moment, the downloaded packages are usable for both Python 2.7 and Python 3.

**Note** The requirements are hardcoded into the script, **not** retrieved from the `requirements.txt` of the project.


Preparing virtualenv in the cluster
===================================

We will assume `mn1` in the examples, as if the virtualenv was being created in MareNostrum cluster. Of course, you may want to change the SSH commands depending on your configuration and the cluster. 

Load the packages
-----------------

A `rsync` command is the quickest way to upload all the downloaded packages:

    rsync -av InstallationUtils/packages mn1:  # will end up in your home by default

We will be using the `virtualenv` package from source, so you can untar it now:

    ssh mn1
    ...
    tar zxvf packages/virtualenv-*.tar.gz

Create the virtualenv
---------------------

Before installing the virtualenv we need to make sure that the Python interpreter is correctly set up. This typically means loading the correct module. For Mare Nostrum cluster, the tested configuration uses the following modules:

    gcc/7.2.0
    impi/2018.1
    mkl/2018.1
    python/3.6.4_ML

Be sure to add the `module load` commands in your `.bashrc` and then logout and login the  Mare Nostrum node.

Once you are logged in again a `python --version` command should yield the version of Python you are planning to use. Now we simply create the virtualenv like this:

    cd virtualenv-*
    python virtualenv.py --never-download --extra-search-dir=../packages newvenv
    source newvenv/bin/activate

**Note** Be wary that if set incorrectly, `extra-search-dir` option will not complain. But `pip` command may end up broken. Also, be sure that the `PYTHONPATH` is correct --if it is dirty because of other modules of some broken exports, the installation may end up failing spectacularly.

If you want the virtualenv in another path, change `newvenv` by the full path of the virtual environment to be created.

**Note** If you are installing a module to be used by other users, you may want to create the virtualenv in `/apps/DATACLAY/<Version>/<venv>`, and ensure that the module adds the matching site-packages folder to the PYTHONPATH.

Install packages
----------------

Before following those steps, be sure to have the virtualenvironment activated.

    pip install --no-index -f <packages_path> -r requirements.txt

Hopefully, everything will work. After installation has finished, you can proceed to set up the dataClay package with `python setup.py install` or `python setup.py develop` depending on your deployment strategy.

Using the environment
=====================

To use the environment, update the `PYTHONPATH` to use the site-packages folder of the virtual environment. If you are using it on your user, add this to you `.bashrc`:

    PYTHONPATH=~/newvenv/lib/python2.7/site-packages:$PYTHONPATH

Or, if you are using a `.lua` modulefile, use this line:

    prepend_path("PYTHONPATH", PROG_HOME .. "/venv_install/lib/python2.7/site-packages")

Adding `pyclay` to the environment
==================================

There are two different approaches in order to use the `pyclay` dataClay library.

Installing into the virtualenv
------------------------------

With the virtual environment active, you can simply go to the `pyclay` folder and run:

    python setup.py install

It is equivalent to use a `pip install dataclay-package.zip`. 

This will install the dataClay library into the environment, which will work but doesn't track changes on the library. If you are creating a testing environment and want to update the source code without reinstalling the package, keep reading. For "static" releases, this is the best approach.

Adding to the `PYTHONPATH`
--------------------------

You can add either to your `.bashrc` (if you are preparing an environment for yourself) or add an additional line to the `.lua` modulefile. See *Using the environment* for examples on what is required to be changed, but now with the folder `/path/to/dataclay/pyclay`.
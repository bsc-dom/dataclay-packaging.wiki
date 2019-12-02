DataClay support python <= 3.6.4

The code is shared in ```PersistentObjects/pyclay``` with the use of [\_\_future\_\_](https://docs.python.org/2/library/__future__.html) and [six](https://pythonhosted.org/six/) in order to ensure the inter-compatibility between the various versions.

For the execution with python3 we suggest to create and use a [virtual environment](https://docs.python.org/3/library/venv.html) with everything required installed by execute <pre><code>python setup.py install </code></pre> in the ```PersistentObjects/pyclay``` folder.

Execution with Docker
========================

For executing the python docker image with python3 you need to go the file ```PersistentObjects/docker-build.sh``` and substitute the line 99 with <pre><code>docker build -f Dockerfile-python3 -t bscdataclay/dspython:$TAG . </code></pre>

Then by executing ```PersistentObjects/dataClayFullStart.sh``` the docker environment will be ready for start python3 applications.

Execution of the tests
========================

Currently there is no way for execute all the test with a script (Like in Python2)

We need to execute manually the test included in folders ```PersistentObjects/pyclay/tests/funtional_tests/``` with the command <pre><code>python -m unittest name </code></pre>
Where name is the name of the file without py.
(Ex. alias_test.py is executed with python -m unittest alias_test)

Execution in cluster (Ex. Marenostrum)
========================

For execute a python3 app in a cluster (Ex. Marenostrum) you have to add the ```virtualenvironment/lib/python3.x/site-packages``` (in Trunk folder) to the `PYTHONPATH` environment. Then you have to load the right modules.

Currently this is automated by the `TrunkPy3` module --which you can load by

    module load DATACLAY/TrunkPy3

and then check the environment with `env | grep PYTHONPATH` and `env | grep DATACLAY`.

As of writing this, the matching environment is `python/3.6.4_ML`. The typical `module` loading commands for everything to work (with COMPSs) are:

    ml gcc/7.2.0
    ml COMPSs/2.3_py3
    ml mkl/2018.1
    ml impi/2018.1
    ml python/3.6.4_ML
    ml DATACLAY/TrunkPy3

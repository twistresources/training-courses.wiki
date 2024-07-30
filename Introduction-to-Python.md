# Introduction to Python

These notes accompany a short course on learning to use Python.

The user is expected to have experience with programming, typically Nodejs or Java.

## Installing python

- ***Conda*** is a python interpreter, and also a package manager. It is a python equivalent of Nodejs and NPM, or Java and Maven.

- We'll use Conda instead of the default python installed on Macs. The benefits will be seen as we go through the course.

- Conda is available within _Anaconda_ and _Miniconda_. They are basically the same, except Anaconda comes with hundreds of packages, which we don't need for this course. Miniconda is faster to install, and extra packages can be downloaded when they are required.

- To install, Google "install conda mac" and install miniconda.

## Hello World
Reference: https://github.com/amfarrell/conda-walkthrough/blob/master/conda-python-helloworld.md

Start a new Terminal session.

    $ conda --version

    conda 24.5.0

    $ conda update conda

    $ conda --version

    conda 24.7.1

Create a new project.

    $ conda create --name training1 -python=3.12
    ...
    $ conda activate training1

    $ python --version
    Python 3.12.4

Change to the project directory.

    $ conda info
         active environment : training1
        active env location : /opt/miniconda3/envs/training1           <--- Where your project lives
    ...
             python version : 3.12.4.final.0
    ...
    
    $ cd /opt/miniconda3/envs/training1
    
    $ ls -l
    total 0
    drwxr-xr-x  3 philipcallender  staff  96 Jul 30 17:46 conda-meta
    drwxr-xr-x  3 philipcallender  staff  96 Jul 30 17:46 etc



### Conda
Reference:


### Jupyter
- hello world

### Python syntax
Reference:
- learn python syntax
    - no curlies
    - if/then
    - loops
    - importing libraries



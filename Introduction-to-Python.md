# Introduction to Python

These notes accompany a short course on learning to use Python.

The user is expected to have experience with programming, typically Nodejs or Java.

## Installing python

Rather than using the default python installed on Macs, or installing a single, fixed version of Python on our machines, we'll use ***Conda***.

Conda is a python interpreter, and also a package manager. It is a python equivalent of Nodejs and NPM, or Java and Maven. It also allows
you to switch back and forth between versions of python and the libraries your project requires.

Conda is available within _Anaconda_ and _Miniconda_. They are basically the same, except Anaconda comes with hundreds of packages. It is the _"everything you are ever likely to need"_ version, and probably good if you want to work offline. On the other hand, Miniconda has only a few base packages so is fast to install, and extra packages can be downloaded any time they are required.

To install conda, Google "install conda mac" and follow the instructions to install miniconda.

## Managing Environments (Projects)
References:  
https://docs.conda.io/projects/conda/en/23.3.x/user-guide/getting-started.html  
https://docs.conda.io/projects/conda/en/23.3.x/user-guide/cheatsheet.html  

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


Any time you start a new Terminal you will need to activate the appropriate conda environment.

Create a second project.

    $ conda create --name training2 -python=3.9        <--- An older version of python
    ...

    $ conda activate training2

    $ python --version
    Python 3.9.19
    
    $ conda info --envs
    # conda environments:
    #
    base                     /opt/miniconda3
    training1                /opt/miniconda3/envs/training1
    training2             *  /opt/miniconda3/envs/training2

For simplicity I'm showing the Terminal prompt as '$' in the commands above, but notice on your machine
that the prompt changes whenever you switch conda environment. For example, `(training2) philipcallender@PhilsMacbook training1 %`.

Note that each time you start a new Terminal you will need to activate the appropriate conda environment.

## Hello World

Change to the project directory.

    $ conda activate training1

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

Create a file named `helloworld.py` using your favorite code editor (e.g. Visual Studio Code).

``` python
#!/usr/bin/env python
def hello():
  print("Hello World!")

if __name__ == '__main__':
  hello()
```

A few things to notice:

- A script header at the top, similar to shell scripts.
- The function declaration.
- No curlies, just indenting.
- The macro variable `__name__`.

Let's run the script.

``` sh
$ python ./helloworld.py
Hello World!
```

This is equivalent to the javascript:

``` javascript
console.log('Hello World')
```

## Python Syntax
We won't try to explain the syntax, but it is worth spending a few minutes to see that the code is similar to NodeJS, but as seen above has a slightly different syntax. Have a look through these references, and you can use them to work out the syntax as required as you write python code in the future.

References:  
https://www.w3schools.com/python/python_syntax.asp  
https://www.tutorialspoint.com/python/python_basic_syntax.htm  
https://www.geeksforgeeks.org/python-syntax/  
[Python for nodejs developers](https://dev.to/rubiin/python-for-nodejs-developers-474l) (No need to sign up)


Exercise 1: Write a program to output the numbers from one to 50.






## Jupyter
_Jupyter Notebook_ is web based interactive development environment. It's great for development where you need to repeatedly run code,
or iteratively refine your code. It saves the history of all the code you run, and allows you to edit and rerun your code. That makes it
great for saving "runable code snippets" as you learn a language.

Jupyter was originally created for python, and now supports other languages as well.

Reference:

https://jupyter.org/





# Introduction to Python

These notes accompany a short course on learning to use Python.

The user is expected to have experience with programming, typically Nodejs or Java.

## Installing python

- ***Conda*** is a python interpreter, and also a package manager. It is a python equivalent of Nodejs and NPM, or Java and Maven.

- We'll use Conda instead of the default python installed on Macs. The benefits will be seen as we go through the course.

- Conda is available within _Anaconda_ and _Miniconda_. They are basically the same, except Anaconda comes with hundreds of packages, which we don't need for this course. Miniconda is faster to install, and extra packages can be downloaded when they are required.

- To install, Google "install conda mac" and install miniconda.

## Managing Environments (Projects)
Reference:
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

# Python Syntax
We won't try to explain the syntax, but it is worth spending a few minutes to see that the code is similar to NodeJS, but as seen above has a slightly different syntax. Have a look through these references, and you can use them to work out the syntax as required as you write python code in the future.

References:
https://www.w3schools.com/python/python_syntax.asp
https://www.tutorialspoint.com/python/python_basic_syntax.htm
https://www.geeksforgeeks.org/python-syntax/
[Python for nodejs developers](https://dev.to/rubiin/python-for-nodejs-developers-474l) (No need to sign up)


Exercise 1: Write a program to output the numbers from one to 50.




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



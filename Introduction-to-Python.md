# Introduction to Python

These notes accompany a short course on learning to use Python.

The user is expected to have experience with programming, typically Nodejs or Java.

## 1. Installing python

Rather than using the default python installed on Macs, or installing a single, fixed version of Python on our machines, we'll use ***Conda***.

Conda is a python interpreter, and also a package manager. It is a python equivalent of Nodejs and NPM, or Java and Maven. It also allows
you to switch back and forth between versions of python and the libraries your project requires.

Conda is available within _Anaconda_ and _Miniconda_. They are basically the same, except Anaconda comes with hundreds of packages. It is the _"everything you are ever likely to need"_ version, and probably good if you want to work offline. On the other hand, Miniconda has only a few base packages so is fast to install, and extra packages can be downloaded any time they are required.

To install conda, Google "install conda mac" and follow the instructions to install miniconda.

## 2. Managing Environments (Projects)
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

## 3. Hello World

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

## 4. Python Syntax
We won't try to explain the syntax, but it is worth spending a few minutes to see that the code is similar to NodeJS, but as seen above has a slightly different syntax. Have a look through these references, and you can use them to work out the syntax as required as you write python code in the future.

References:  
https://www.w3schools.com/python/python_syntax.asp  
https://www.tutorialspoint.com/python/python_basic_syntax.htm  
https://www.geeksforgeeks.org/python-syntax/  
[Python for nodejs developers](https://dev.to/rubiin/python-for-nodejs-developers-474l) (No need to sign up)


Exercise 1: Write a program to output the numbers from one to 50.






## 5. Jupyter
_Jupyter Notebook_ is web based interactive development environment. It's great for development where you need to repeatedly run code,
or iteratively refine your code. It saves the history of all the code you run, and allows you to edit and rerun your code. That makes it
great for saving "runable code snippets" as you learn a language.

Jupyter was originally created for python, and now supports other languages as well.

Reference:

https://jupyter.org/

#### Installing JupyterLab

``` bash
$ conda activate training1  
$ cd /opt/miniconda3/envs/training1
$ pip install jupyterlab  
...
$ jupyter lab
```

Jupyter Lab is a web based IDE environment.


#### Installing Jupyter Notebook

``` bash
$ pip install notebook  
$ jupyter notebook  
```

Jupyter Notebook is a simplified version of JupyterLab.

In the web page that is displayed, select `New`->`Python 3 (ipykernel)`. This will create a new file named _Untitled.ipynb_, which 
you can rename if you wish.

Double click on this file to open it.

![2024-07-30_21-59-12](https://github.com/user-attachments/assets/a7479b4f-80c4-4f8a-bcc9-f3734f405c18)

This page allows code to be entered and run, but rather than being a single file it is a selection of snippets.

In the text box, enter `print('Hi There') and press Command-Return.
You should see your message displayed, and the cursor remains in the same text box.

![2024-07-30_22-48-10](https://github.com/user-attachments/assets/490d3753-146b-4b3f-b2da-8cd80006a752)

Now change the message to 'Goodbye' (or whatever you choose) and press *SHIFT*-Return.

This will run the code again, but this time it will open a new text box so you can try different code.

This time enter `a = 10` and run the command with SHIFT-Return.

In the next text box enter `print(a)` and run it.

Note that the value of _a_ is retained - these code snippets maintain context, and are part of the same program.

![2024-07-30_22-11-57](https://github.com/user-attachments/assets/c3fabec2-b78e-4361-a951-ac118813e818)

At any time you can go back to any previous code snippets and edit or re-run them.

The snippets can be multi-line, and contain as much code as you wish.

#### Where is this useful?

This _notebook_ functionality is great when you are learning a new language, because as a side effect of trying things out you keep a
record of everything you've tried. You can refer back to the notebook at any time.

This functionality is also really useful to keep a back trace of everything you try while experiementing.

_Data Science_ is the task of trying to understand data to predict things.
For example, "What wave formations cause the most damage to a coastline?".
This may involve thousands of variables over an extended period, regarding waves in the ocean, weather patterns, and metrics
about erosion and other factors".

Other examples might be trying to determine how the layout of a supermarket affects sales of various products.

Such correlations are generally not obvious, and might actually be extremely complex. The reason it is called _Data Science_ is
because it uses the "scientific method" to try to understand the data:
1. come up with a hypothesis (a theory)
2. perform experiments
3. analyse the results to see if they support the hypothesis
4. Adjust the theory and start again.

_Machine Learning_ (ML) is where you let software try to find patterns in the data, by applying various prediction algorithms to the data.

The relevance here, is that Jupyter notebooks allows you to run steps and code snippets over and over with slight changes. For example:

1. Load data from a file or database.
2. Massage the data into a different format.
3. Try out an algorithm to look for patterns in the data.
4. Use graphs, tables and other forms to display any correlations found.

Jupyter really simplifies this iterative process, and allows you to leave and come back later, and review what you have already tried.

## 6. Importing packages

Like _npm_ and _maven_ python allows packages (called modules) to be downloaded and used by your code.

Here's a simple example to try.

``` python
import datetime
now = datetime.datetime.now()
print(now)
```

![2024-07-30_22-31-37](https://github.com/user-attachments/assets/b1931944-d0ab-40ff-889c-4edceeb408b8)


The `datetime` package is already on your machine, but if a package is missing it can be downloaded from the command line.

``` sh
$ pip install <package name>
```

A list of packages can be found at https://pypi.org/.




## Summary

This is hopefully enough to get you started with Python, and you can research the rest as you work on the other training courses using python. When you are already an expert with Java and/or NodeJS, it's a pretty easy conversion. :-)


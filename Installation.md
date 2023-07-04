Vasco requires Python 3.11, although it is possible that at least 3.9 is enough.

The list of required Python packages can be found in `Pipfile`.

### Linux
The easiest way is to install everything with `pipenv`. Just run

    pipenv install

and then enter the virtual environment with

    pipenv shell

or create a virtualenv manually and add packages to it. Then build the GUI file with Qt6 with

    make

or just run the command inside the `Makefile`.

The main program is run with

    ./main.py

### Windows
May God have mercy on your soul. It can be done, but I cannot help you.
You need to install all the packages, then build the GUI and run `main.py` as well.
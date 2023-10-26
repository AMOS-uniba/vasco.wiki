Vasco officially requires Python 3.11, although anything >=3.9 should be fine.

The list of required Python packages can be found in `Pipfile`.

### Linux
The easiest way is to install everything with `pipenv`. Just run

    pipenv install

and then enter the virtual environment with

    pipenv shell

or create a virtualenv manually and add packages to it if preferred.
Then build the GUI with PyQt6 using

    make

or run the commands inside `Makefile` manually.

The main program is run with

    ./vasco-gui.py

### Windows
Being a high-level Python application with no specific needs for system calls and such,
Vasco also works on Windows, though your mileage may vary.
You need to install all the packages, then build the GUI and run `vasco-gui.py` as well.
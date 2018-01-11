## Python

* Install [Python 3.4.x](https://www.python.org/downloads/) or above.
* Note that Python 2 will not be compatible to the materials in this course.

## PyCharm

* Install [PyCharm](https://www.jetbrains.com/pycharm/download/). You can get the professional version by applying for the [academic license](https://www.jetbrains.com/student/).
* Lauch PyCharm and create a new project:
   * Select `Pure Python` on the left pane.
   * Choose (or make) a directory called `data-science`.
   * Choose an interpreter that is `3.4.x` or above.
   * Click the gear button on the righthand side and select `Create VirtualEnv`. Give `env` as name and choose the `data-science` directory you just created as location.
   * Click the `Create` button at the bottom.
* Install `requests`:
  * Open the `Preferences` pane from the menu and search for `Project Interpreter`.
  * Click the `+` sign at the bottom of the `Project Interpreter` pane.
  * Search for `requests` and click the `Install Package` button.
* Create the python package called `src`.
* Create the python file called [`getting_started.py`](../blob/master/src/getting_started.py) and paste the following code:
   ```python
   import requests
   r = requests.get('http://www.mathcs.emory.edu/~choi')
   print(r)
   ```
* Run the program by choosing `[Run -> Run]`.
* If you see the following output on the console, your program runs successfully.
   ```
   <Response [200]>
   ```

## Jupyter Notebook

* Install [Jupyter Notebook](http://jupyter.readthedocs.io/en/latest/install.html).
* On a terminal, go to the `data-science` directory.
* Enter the following command to activate the virtualenv:
   ```bash
   $ env/bin/activate
   ```
* Enter the following command to launch Jupyter Notebook:
   ```bash
   (env) $ jupyter notebook
   ```
* On the web-browser where it is launched, create a new notebook and followed the steps in [`getting_started.ipyn`](../blob/master/doc/getting_started.ipynb).
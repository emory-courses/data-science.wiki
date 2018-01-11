## Python

* Install [Python 3.4.x](https://www.python.org/downloads/) or above. Note that Python 2 will not be compatible to this course.

## PyCharm

* Install [PyCharm](https://www.jetbrains.com/pycharm/download/). You can get the professional version for free by applying for the [academic license](https://www.jetbrains.com/student/).
* Lauch PyCharm and create a new project:
   * Select `Pure Python` on the left pane.
   * Choose (or make) a directory called `data-science`.
   * Choose an interpreter that is `3.4.x` or above.
   * Click the gear button on the righthand side and select `Create VirtualEnv`. Give `env` as name and choose the `data-science` directory you just created as location.
   * Click the `Create` button at the bottom.
* Install `numpy`:
  * Open the `Preferences` pane from the menu and search for `Project Interpreter`.
  * Click the `+` sign at the bottom of the `Project Interpreter` pane.
  * Search for `numpy` and click the `Install Package` button.
* Create the python package called `src`.
* Create the python file called [`test_numpy.py`](../blob/master/src/test_numpy.py) and paste the following code:

```python
import numpy as np

a = np.array([[0, 1, 2], [3, 4, 5]])
b = np.array([[4, 5, 6], [7, 8, 9]])
c = a + b

print(c)
```

* Run the program by choosing `[Run -> Run]`.
* If you see the following output on the console, your program runs successfully.

```
[[ 4  6  8]
 [10 12 14]]
```

## Quiz

* Submit `test_numpy.py`: https://canvas.emory.edu/courses/41979/assignments/101808
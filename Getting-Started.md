## Python

* Download and install [Python 3](https://www.python.org/downloads/). Make sure to install version `3.x.x`, not `2.x.x`.

## PyCharm

* Download and install [PyCharm](https://www.jetbrains.com/pycharm/download/). You can get the professional version for free by applying for the [academic license](https://www.jetbrains.com/student/).
* Lauch PyCharm and create a new project called `Data-Science`:
   * Select `Pure Python` on the left pane.
   * Choose an interpreter that is `3.4.x` or above.
* Install `numpy`:
  * Open the `Preferences` pane from the menu and search for `Project Interpreter`.
  * Click the `+` sign at the bottom of the `Project Interpreter` pane.
  * Search for `numpy` and click the `Install Package` button.
* Create the python package called `src`.
* Create the python file called [`test_numpy.py`](../../blob/master/src/test_numpy.py) and paste the following code:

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
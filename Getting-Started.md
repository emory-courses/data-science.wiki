## Python

* Download and install [Python 3](https://www.python.org/downloads/). Make sure that you install version `3.x.x`, not `2.x.x`.

## PyCharm

* Download and install [PyCharm](https://www.jetbrains.com/pycharm/download/). You can get the professional version for free by applying for the [academic license](https://www.jetbrains.com/student/).
* Lauch PyCharm and create a new project called `Data-Science`:
   * Select `Pure Python` on the left pane.
   * Choose an interpreter that is `3.4.x` or above.
* Create the python package called `src`.
* Create the python file called `test.py` and paste the following code:

```python
import numpy as np

a = np.array([[0,1,2],[3,4,5]])
b = np.array([[6,7,8],[9,0,1]])
c = a + b
print(c)
```

* Run the program by choosing `[Run -> Run]`.
* If you see the following output on the console, your program runs successfully.

```
[[ 6  8 10]
 [12  4  6]]
```
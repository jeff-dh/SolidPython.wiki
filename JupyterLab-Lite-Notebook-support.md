SolidPython2 can be rendered inside a Jupyter Notebook using [JupyterSCAD](https://github.com/jreiberkyle/jupyterscad).

```python
%pip install -q jupyterscad

from solid2 import cube
from jupyterscad import render

obj = cube(3, 2, 1)
render(obj)
```
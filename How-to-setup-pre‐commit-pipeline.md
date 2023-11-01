The `pre-commit` pipeline will work as below:

![](https://images.viblo.asia/1edfbbbd-f80b-4491-963b-307462624783.png)

To setup, after installing all requirements, make sure it has the `flake8, black, pre-commit` package by this command:
```
pip install flake8
pip install black
pip install pre-commit
```

Then run this command to install the hook
```
pre-commit install
```

After that, every time you create a new commit, the pipeline will be triggered and make sure that you pass the code standard and auto-fix some fixable problems.
# EXERCISES

The code files included in the code download for this chapter don't have the fixes. They just have the broken code. Even if you plan to do most of your debugging with an IDE. I encorage you to try the debugging techniques in this chapter to help you understand how to use the flags and pdb commands.

1. **(DONE)** Create a new virtual environment and install Cards in editable mode.

2. **(DONE)** Run pytest and make sure you see the same failures listed in the chapter.

3. **(DONE)** Use `--lf` and `--lf -x` to see how they work.

4. **(DONE)** Try `--stepwise` and `--stepwise-skip`. Run them both a few time. 

5. **(DONE)** Use `--pdb` to open pdb at a test failure.

6. **(DONE)** Use `--lf --trace`to open pdb at the start of the first failing test.

7. **(DONE)** Fix both bugs and verify with a clean test run.

8. **(DONE)** Add breakpoint() somewhere in the source code or test code and run pytest with neither --pdb or --trace.

9. **(SKIP)** (Bonus) Break something again and try IPython for debugging.

    - Install IPython with `pip install ipython`

    - You can run it with:

        - pytest --lf --trace --pdbcls=IPython.terminal.debugger:TerminalPdb
        - pytest --pdb --pdbcls=IPython.terminal.debugger:TerminalPdb
        - Put `breakpoint()` somewhere in the code and run `pytest --pdbcls=IPython.terminal.debugger:TerminalPdb
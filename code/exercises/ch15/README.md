# EXERCISES

Walking through the steps to go from `pytest-skip-slow` to `pytest-skip-slow-full` will help you learn how to build and test a plugin.

The supplied source code includes the following:

- local (the local conftest plugin)
- pytest-skip-slow (just the copy from local into new names)
- pytest-skip-slow-final (a possible final layout for the completed plugin)

1. **(DONE)** Try out `-v, --slow`, and `-v -m slow --slow` in the local directory.

2. **(DONE)** Go to `pytest-skip-slow` directory.

3. **(DONE)** `pip install flit` and run `flit init`. Use your own information.

4. **(DONE)** Modify the `pyproject.toml` file as described in the chapter.

5. **(DONE)** Run `flit build` and try out the generated wheel.

6. **(DONE)** Add tests and a `tox.ini` file to run tests with either `pytest` or `tox`.

7. **(SKIP)** *(Bonus)* Create a plugin with a fixture, instead of hook functions. Especially within teams or a large project, using common fixtures can really speed up test development. The fixture could be something that returns interesting data, or fake data, or a connection to a temporary database, filled or empty. This really could be anything. Try to make if useful for something you are interested in or useful for a project you are working on.
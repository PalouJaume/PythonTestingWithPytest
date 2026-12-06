# Exercises

pytest is incredibly powerful by itself. However, it's important to understand the range and power achievable with the additions of plugins. Taking a moment to explore the resources available and trying a few  plugins really help you to remember where to look when you actually need help on a real testing project.

1. Head over to `pypi.python.org` with your favorite browser. Search for `pytest-`.

    - How many projects are listed ? 10000+

2. Activate the virtual environment you were using in Chapter 13.

    - Run the full test suite.
    - How long does it take ? 0.17s

3. Install `pytest-xdist`.

    - Re-run the tests with `-n=auto`.
    - What was the time for the test suite ? 1.32s
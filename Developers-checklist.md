Some (non-obvious) things to check/to know when contributing to AiiDA
=====================================================================

* For requirements, update both the ``requirements.txt`` file (but this might be dropped), but most importantly the ``setup_requirements.py`` file, with the specific version you know works (and that should be the most recent version available if possible).

* For optional requirements, add them to the ``optional_requirements.txt`` file, but also to the ``extras_require`` section in the ``setup_requirements.py`` file.

* If you change compulsory requirements, remember to also update the file in ``docs/requirements_for_rtd.txt`` that are used to compile the documentation on read the docs. This is needed to load and parse the documentation/docstrings. Note that this typically coincides with the ``requirements.txt``, without however the ``psycopg2`` requirement.

* If you add static files (anything that is not a python file/module), these will not be installed with ``pip``. To include them, add them in the ``MANIFEST.in`` file using the same syntax as the examples you find there (or look online for the docs).

* Make sure to import from aiida and submodules only on function level rather than module level whenever possible. (unnecessary module level imports are frequently responsible for unresponsive `verdi` commands
Some (non-obvious) things to check/to know when contributing to AiiDA
=====================================================================

* Make sure that the version numbers of all the dependencies in the ``setup_requirements.py`` file are updated with the specific version of the dependency that is known to work. The method to do this is explained in the section below.

* If you change any compulsory requirements in the previous step, the ``docs/requirements_for_rtd.txt``, which is used to compile the documentation on read the docs, also has to be updated. This is needed to load and parse the documentation/docstrings. To do this you can simply run the script `docs/update_req_for_rtd.py` in `aiida_core` and commit the changes.

* If you add static files (anything that is not a python file/module), these will not be installed with ``pip``. To include them, add them in the ``MANIFEST.in`` file using the same syntax as the examples you find there (or look online for the docs).

* Make sure to import from aiida and submodules only on function level rather than module level whenever possible. (unnecessary module level imports are frequently responsible for unresponsive `verdi` commands

Updating the setup_requirements.py
----------------------------------
* For this task you need the `update_setup_requirements.py` scripts from the `aiida_helpers` repository
* Replace the version requirements for all the dependencies in the `setup_requirements.py` that have an `==` operator to `>=`, except for those packages that are in the package blacklist in the `update_setup_requirements.py` script.
* Create a clean virtual environment and run `pip install -e .[ALL_EXTRAS]` where you replace `ALL_EXTRAS` with all the available requirement extra groups.
* Run the tests and revert dependency versions to specific versions until all the tests pass
* Run the command `pip freeze > pip.freeze` to create a list of all the dependencies and their version numbers that are currently installed in the virtual environment. We now know that these are the most recent version numbers that will work with `aiida_core`
* To automatically replace the version numbers in `setup_requirements.py` with those in the `pip.freeze` file, you can run the `update_setup_requirements.py` helper script:  
`aiida_helpers/helpers/update_setup_requirements.py setup_requirements.py pip.freeze -n`  
By using the `-n` flag, the new `setup_requirements.py` will be printed to `stdout`. If you are happy with the result, you can omit the `-n` dry run flag and the `setup_requirements.py` will be overwritten with the new versions.
* Commit the changes
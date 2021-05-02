### Background

Since 2017 (v0.11.0), AiiDA offered a `PluginTestCase` class that made it easy for plugin developers set up a fully functioning test environment.
The test class was originally designed to work with the `unittest` package, but testing in aiida-core (as well as most plugins) moved to `pytest`.

The `PluginTestCase` class could still be run through `pytest` (and the [aiida-plugin-cutter](https://github.com/aiidateam/aiida-plugin-cutter) included an example of this), but as testing through `unittest` is being deprecated, the `PluginTestCase` only adds extra code to maintain and will be removed.

### Migrating to `pytest`
The canonical way of writing tests in pytest is through simple test functions and pytest fixtures. See the [pytest documentation](https://docs.pytest.org/) for details.

However, pytest *also* offers support for test classes with unittest-style `setup` methods.
Below we show a minimalist approach of removing the dependency on the `PluginTestCase`:


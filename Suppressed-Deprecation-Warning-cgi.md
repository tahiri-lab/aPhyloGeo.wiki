We have suppressed the following Python deprecation warning to improve the user experience when running tests:

```
DeprecationWarning: 'cgi' is deprecated and slated for removal in Python 3.13
```

This warning originates from the `ete3` dependency and does not affect the functionality of aPhyloGeo. To prevent it from cluttering test output, we added the following configuration in `pyproject.toml`:

```toml
[tool.pytest.ini_options]
filterwarnings = [
  "ignore:.*cgi.*:DeprecationWarning"
]
```

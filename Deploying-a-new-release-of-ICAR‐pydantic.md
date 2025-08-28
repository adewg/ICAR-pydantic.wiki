1. Bump version in `icar_pydantic/__init__.py`
   For public releases
   ```python
   VERSION = (0, 1, 0)`
   ```
   For development releases that needs to be installed explicitely
   ```python
   VERSION = (0, 1, 0, "dev1")`
   ```

2. Commit and push
3. Create a new tag matching the version (ex: `0.1.0` or `0.1.0.dev1`)
   ```bash
   git tag 0.1.0
   ```
4. Push tag
   ```bash
   git push origin 0.1.0
   ```
5. Wait for the [github action](https://github.com/adewg/ICAR-pydantic/actions) to complete
6. Go see the new release on pypi https://pypi.org/project/ICAR-pydantic/
1. Increment version in `regress.__init__.py` to `$VERSION`.
2. `venv/bin/python setup.py check -s`
3. `venv/bin/python setup.py sdist`
4. `git tag v$VERSION`
5. `git push --tags`
6. Edit and publish release at https://github.com/aptakhin/regress/releases
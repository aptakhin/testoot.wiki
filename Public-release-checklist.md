* `git checkout master`
* `git diff | grep . && echo 'Uncommited diff'`
* Remove `dev` from already incremented version in `regress/__init__.py`. Now it's SemVer `$VERSION`.
* `./TEST.sh`
* `venv/bin/pytest -s tests --canonize` manual console runs
* `venv/bin/python setup.py check -s`
* `venv/bin/python setup.py sdist`
* VERSION=\`PYTHONPATH=. python -c 'import testoot; print(testoot.version)'\`
* `twine upload dist/testoot-$VERSION.tar.gz`
* `git commit -a -m "v$VERSION"`
* `git tag v$VERSION`
* `git push --tags`
* Edit and publish release at https://github.com/aptakhin/testoot/releases
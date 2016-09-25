# Release HOWTO

The following document should be followed for anyone wishing to release Podaacpy.

## Update setup.py and Docs conf.py

Ensure that [_version variable within setup.py](https://github.com/lewismc/podaacpy/blob/master/setup.py#L45) and [version and release variables within conf.py](https://github.com/lewismc/podaacpy/blob/master/docs/source/conf.py#L74-L76) indicate the version you intend to release. Note, this needs to contain semantic versioning e.g. 0.2.0

## Create a Tag for the Release
Create a tag with the following command

```git tag -a <VERSION> -m "Podaacpy <VERSION>"```

Push the tag to remote Github server

```git push --tags```

## Publish to PyPi
Upload your package to PyPI Test

First lets set up a test

### Test Pypi

```python setup.py register -r pypitest```

This will attempt to register your package against PyPI's test server, just to make sure you've set up everything correctly. If all is good then run.

### Test Upload

```python setup.py sdist upload -r pypitest```

You should get no errors, and should also now be able to see your library in the test PyPI repository.

### Upload to PyPI Live

Once you've successfully uploaded to PyPI Test, perform the same steps but point to the live PyPI server instead. To register, run:

### Publish to Pypi

```python setup.py egg_info -Rb '' sdist register upload```

You should now see the package present within Pypi.

#Conclusion

If all went well, you've successfully released Podaaacpy. You can now increment the _version variable within setup.py

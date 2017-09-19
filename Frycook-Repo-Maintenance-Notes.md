to bump version and upload to pypi:
* bump up version number in setup.py
* bump up version number in frycook/__init__.py
* from the src directory, python setup.py sdist upload

to update the docs:
* update the README.md file to add the latest version
* update docs/source/conf.py with the correct version number
* build the docs
* in a different directory, clone frycook from github, then check out the gh-pages branch
* make a new directory for the new version under "en"
* copy the frycook/docs/build/* files into the new version dir
* copy the frycook/docs/build/* files into the "latest" dir
* copy the frycook/README.md file into the root dir
* commit these changes to the gh-pages branch & push them

to commit all changes:
* commit and push changes to frycook master branch
* add a release in github to signify this release

updating frycook for new version:

publish to pypi:

[ ] update version in frycook/src/setup.py  
[ ] update version in frycook/src/frycook/__init__.py  
[ ] update version in frycook/docs/source/conf.py  
[ ] change to frycook/src directory  
[ ] run: python setup.py sdist upload  
[ ] add link for docs for new version in frycook/README.md  
[ ] check in and push the changes  
[ ] create a release in github for this checkin  

updating docs:

[ ] change to frycook/docs  
[ ] activate the virtualenv  
[ ] run: makeit.sh  
[ ] checkout gh-pages branch in another dir  
[ ] create new directory for version in frycook/en/  
[ ] clear out latest directory: frycook/en/latest  
[ ] copy latest docs to both directories  
[ ] check all this in  
[ ] push to github  
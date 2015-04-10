> [[Home]] ▸ **Contribute**

`socialmedia` is built with [CoffeeScript](http://coffeescript.org) and uses [Grunt](http://gruntjs.com) based workflow. Use following guidelines to setup a workflow and contribute.

### Prerequisites
* [CoffeeScript (http://coffeescript.org)](http://coffeescript.org)
* [Node (http://nodejs.org)](http://nodejs.org)
* [Grunt (http://gruntjs.com)](http://gruntjs.com)
* [Git (http://git-scm.com)](http://git-scm.com)

### Setup
Fork the repository and change directory.
```shell
git clone https://github.com/jabranr/socialmedia.git
cd path/to/socialmedia
```
Create a new branch from `Master` branch:
```shell
git checkout -b {YOUR_BRANCH_NAME}
```
Run following to install dev dependencies.
``` shell
npm install
```
Run following to start the workflow and watch for changes:
``` shell
grunt watch
```
Add test(s) to `test/tests.js` for potential changes
Add/edit the files in `dev/coffee/` directory

### Testing
Run and confirm test results with following methods:

**Using Browser:**

If you have PHP installed then fire up a local server as following:
``` shell
cd path/to/socialmedia
php -S localhost:8000
```
Open `http://localhost:8000/test/index.html` in a browser

**Using Terminal:**

Run following to test in terminal:
``` shell
cd path/to/socialmedia
mocha-phantomjs test/test.js
```
See tests pass or fail and action accordingly

### Committing changes
Once happy with changes, commit them as following:
``` shell
git status
git add .
git commit -m '{YOUR_COMMIT_MESSAGE}'
```
Push changes `git push origin {YOUR_BRANCH_NAME}`

Create a new pull request

Wait for a review and your changes to be merged :+1:

> [Further reading & Example](http://jabran.me/projects/socialmedia-js/)

[![Analytics](https://ga-beacon.appspot.com/UA-50688851-1/socialmedia/wiki/Contribute)](https://github.com/igrigorik/ga-beacon)
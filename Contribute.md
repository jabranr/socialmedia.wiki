> [[Home]] ▸ **Contribute**

`socialmedia` uses [Grunt](http://gruntjs.com) based workflow. Use following guidelines to setup a workflow and contribute.

### Prerequisites
* Node ([http://nodejs.org](http://nodejs.org))
* Grunt ([http://gruntjs.com](http://gruntjs.com))
* Git ([http://git-scm.com](http://git-scm.com))

### Setup
Fork the repository and change directory.
```shell
$ git clone https://github.com/jabranr/socialmedia.git
$ cd path/to/socialmedia
```
Create a new branch from `master` branch:
```shell
$ git checkout -b {YOUR_BRANCH_NAME}
```
Run following to install dev dependencies.
```shell
$ npm install
```
Run following to start the workflow and watch for changes:
```shell
$ grunt watch
```
Add test(s) to `test/tests.js` for potential changes
Add/edit the files in `src/` directory

### Testing
Run and confirm test results with following methods:

**Using Browser:**

Simply open the `test/index.html` in a browser of your choice to see test results.

**Using Terminal:**

Run following to test in terminal:
```shell
$ cd path/to/socialmedia
$ mocha-phantomjs test/test.js
```
See tests pass or fail and action accordingly

### Commit changes
Once happy with changes, build files as following:
```shell
$ grunt build
```

Once happy with changes, commit them as following:
```shell
$ git status
$ git add .
$ git commit -m '{YOUR_COMMIT_MESSAGE}'
```
Push changes `git push origin {YOUR_BRANCH_NAME}`

Create a new [pull request](https://github.com/jabranr/socialmedia/compare)

Wait for a review and your changes to be merged :+1:

> [Further reading & Example](http://jabran.me/projects/socialmedia-js/)

[![Analytics](https://ga-beacon.appspot.com/UA-50688851-1/socialmedia/wiki/Contribute)](https://github.com/igrigorik/ga-beacon)
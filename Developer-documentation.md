# Introduction

gamma-sky.net is an open-source, open data webpage, released under the MIT license.
You are welcome to use and modify it as you like. (Basically the MIT license says that you have to give attribution when copying and modifying the code).

We would love to receive contributions!

This page has some information for developers.
If you would like to run the webpage on your local machine or contribute some data or feature, please read the instructions below.
If you have any further questions or issues, please contact us; we're happy to help.

### Our implementation:

* gamma-sky.net is implemented as a [single-page application](https://en.wikipedia.org/wiki/Single-page_application).
* gamma-sky.net is a static website hosted on Github pages.
* [Python](https://www.python.org/) scripts are used to prepare the input data.
* The single-page application is implemented with the [Angular 2](https://angular.io/) framework.
* For visualisation [Aladin Lite](http://aladin.u-strasbg.fr/AladinLite/) is used.

# Getting started

## Repo

To get started with gamma-sky net development, start by cloning the `gamma-sky` git repo:

    $ git clone https://github.com/gammapy/gamma-sky
    $ cd gamma-sky

All the code to produce the website is there.

## Python

* To prepare the image and catalog data for the webpage [Python](https://www.python.org/) scripts are used.
  The following packages are used for part of the process:
  * http://www.astropy.org/
  * http://gammapy.org/
  * http://healpy.readthedocs.io/

To install this software, we recommend you use Python 3.5 and get it from https://www.continuum.io/downloads .

    conda config --add channels conda-forge
    conda install cython numpy pandas click astropy healpy
    pip install git+https://github.com/gammapy/gammapy.git#egg=gammapy

Once you have the Python packages installed, you can use these commands:

    $ python make.py cat all

## Javascript

* Install Node (https://nodejs.org/). This will install the NPM (https://www.npmjs.com/) package management command line tool.
* Install the Angular CLI (https://cli.angular.io/) using this command: `npm install -g angular-cli`

Install all NPM packages used by the website (this will take a few minutes and download 250 MB of files into the `node_modules` folder, that's how modern Javascript works these days, it's normal).

    $ npm install

## Serve

Now you should be able to serve the gamma-sky app:

    $ ng serve

This should compile the app and open up your web browser after a few seconds.


# Deploying to GitHub Pages

We set up our project so that all scripts and raw code are located in the `master` branch, while only our bundled app is located in the `gh-pages` branch.

## General steps

#### These steps that must be taken to deploy any changes in the code to GitHub Pages.

\*Note: Make sure the `dist/` directory has been temporarily removed from `.gitignore` in the `master` branch. Then the following commit can be made:

    git add .gitignore && git commit -m 'prepare for deploy'

This first line is used to build and bundle the app into the `dist` folder using angular-cli (in the `master` branch).

    ng build --target=production --aot=false --base-href ./

Next, we call the following commands to copy our bundled files to the `gh-pages` branch:

    git checkout gh-pages
    git rm -rf .
    git checkout HEAD -- .gitignore
    git checkout master -- dist
    mv dist/* .
    rmdir dist

Lastly, commit and push to `gh-pages`:

    git add .
    git commit -m '<commit message>'
    git push --force origin gh-pages

Be sure to check the website and ensure everything is working properly!


## Configure what gets bundled in `dist`

If any other files that are not within the `src/app` directory need to be sent to the `gh-pages` branch (e.g. JSON data files), you can configure the "assets" property of `angular-cli.json`:

```
...
"assets": [
   ...
  <add file/folder here - base directory is "src">
      ]
```



# Notes:

## Line endings

Our project's code uses LF line endings. If you are using OS X or Linux, this should not be something to worry about, as these operating systems are already configured in this way. However, if you are on a Windows machine, we ask you to change your line endings by running the following command. More information can be found [here](https://help.github.com/articles/dealing-with-line-endings/).

    $ git config --global core.autocrlf true

## Updating packages/node modules

If you pull from the repo and can't successfully build on `ng serve` anymore, you will most likely have to update (or downgrade) your . Check to see if you're up-to-date with the project's packages by calling:

    $ npm outdated

From here, you can update a specific package with:

    $ npm update [package name]@[version]

Another solution is to reinstall and update your node modules in the project folder as a whole. You can do so by calling the following:

    $ rm -rf node_modules
    $ npm install
    $ ng serve

## Google Analytics

We implemented tracking via Google Analytics in v0.3 of gamma-sky.net. The tracking code was simply added to the `index.html` file and triggers when the user loads the webpage. However, since the website is a single-page Angular2 application, changing routes from e.g. the MapView to the CatView will not trigger a new pageview. A workaround must be implemented (many exist) in order to track the website's individual views.

[link](https://analytics.google.com/analytics/web/?hl=en#report/defaultid/a91030789w135059314p139186626/)

Currently, only users with permission may view the status of gamma-sky.net on Google Analytics.
# Introduction

This webpage has some information for developers.
If you would like to run the webpage on your local machine or contribute some data or feature, please read this.
And if you have any questions or issues, please contact us, we're happy to help.

# How it works

* gamma-sky.net is implemented as a [single-page application](https://en.wikipedia.org/wiki/Single-page_application). It is a static website.
* To prepare the image and catalog data for the webpage [Python](https://www.python.org/) scripts are used.
  The following packages are used for part of the process:
  * http://www.astropy.org/
  * http://gammapy.org/
  * http://healpy.readthedocs.io/
* The single-page application is implemented using the https://angular.io/ framework.
* For visualisation http://aladin.u-strasbg.fr/AladinLite/ is used.
* The website is hosted on Github pages.

# Getting started

## Javascript

To get started with gamma-sky net development, start by installing some things:

* Install Node (https://nodejs.org/). This will install the NPM (https://www.npmjs.com/) package management command line tool.
* Install the Angular CLI (https://cli.angular.io/) using this command: `npm install -g angular-cli`

## Repo

Next clone the `gamma-sky` git repo:

    $ git clone https://github.com/gammapy/gamma-sky
    $ cd gamma-sky

Install all NPM packages used by the website (this will take a few minutes and download 250 MB of files into the `node_modules` folder, that's how modern Javascript works these days, it's normal).

    $ npm install

## Python

Prepare the input data

    $ python make.py maps
    $ python make.py catalog

## Serve

Now you should be able to serve the gamma-sky app:

    $ ng serve

This should compile the app and open up your webbrowser after a few seconds.
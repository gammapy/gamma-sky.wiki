# Idea

**[gamma-sky.net](http://gamma-sky.net)** is a novel interactive website designed for exploring the gamma-ray sky.

It is designed for professional astronomers and the general public alike.

We've overlaid survey images of varying energies onto a three-dimensional sky map, then pinpointed gamma-ray source catalog data onto the sphere. This setup allows for easily navigating the sky and comparing data across catalogs.Our website allows users to quickly browse or deeply investigate a source.

###Open-source, open-data

We have made all of our data, from catalogs to images, freely available to everyone. Our content is downloadable from our webpage. (To be implemented)

<br>
# Features

* Gamma-ray images displayed on a sphere visualization

* Pan and zoom

* Powerful search tools to locate objects by name, association or coordinate position

* Export and share a certain view of the sky map

* Toggle and view specific catalog layers and sky images

* Informative pop-ups over each source

<br>
# Data

The resource incorporates high-energy survey images and catalog information generated from the 3FGL and 2FHL catalogs of the [Fermi Large Area Telescope (Fermi-LAT)](http://fermi.gsfc.nasa.gov/). We've also implemented the [SNRcat](http://www.physics.umanitoba.ca/snr/SNRcat/) catalog (currently using a version from 2015-02-08).

We will soon add more all-sky image and catalog data to the website, including from the [Planck satellite](http://www.esa.int/Our_Activities/Space_Science/Planck) and the [High Energy Stereoscopic System (H.E.S.S)](https://www.mpi-hd.mpg.de/hfm/HESS/) Galactic Plane survey upon its public release.

<br>
# Implementation

* The [Gammapy](http://docs.gammapy.org/en/latest/) and [Astropy](http://www.astropy.org/) Python packages were used to make scripts that generate catalog and map data.

* The architecture of our static webpage is organized with the [Angular 2](https://angular.io/) framework. Using Angular, we've compiled the site into a single-page app.

* The sphere interface was created and the maps were overlaid using the [Aladin Lite](http://aladin.u-strasbg.fr/aladin.gml) tool.

<br>
# Status + Plan

Our website is a new project, having been deployed very recently in **early June 2016**.

We have plans for many further implementations for the portal, including visualizations such as Python-generated light curves.

<br>
# Join Us!

We continue to expand our website and its content through collaborations and feedback.

If you would like to contribute data or code, or simply leave us comments and feature requests, contact [Christoph Deil](https://github.com/cdeil) or [Arjun Voruganti](https://github.com/vorugantia). We would greatly appreciate it!

<br>
## Acknowledgements

* Centre de Données astronomiques de Strasbourg (CDS) for producing and hosting HIPS images, and developing the Aladin Lite client

* GitHub Pages for hosting our website

* Data resources: [Fermi-LAT](http://fermi.gsfc.nasa.gov/), [SNRcat](http://www.physics.umanitoba.ca/snr/SNRcat/)

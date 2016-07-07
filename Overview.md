Welcome to the gamma-sky.net wiki!

Here you will find the full documentation to our website, **<http://gamma-sky.net>**.


# Idea

gamma-sky.net is a novel interactive website designed for exploring the gamma-ray sky.

It is designed for professional astronomers and the general public alike.

We've organized catalog data tables from gamma-ray sources and pinpointed them onto a three-dimensional sky map. This interconnection between tables and images allows for easily navigating the sky and comparing data across various catalogs. Our website allows users to quickly browse or deeply investigate a source.

###Open-source, open-data

We have made all of our data, from catalogs to images, freely available to everyone. Our content is downloadable from our webpage. (To be implemented)

<br>
# Features

* Gamma-ray images displayed on a sphere visualization

* Pan and zoom features

* Powerful search tools to locate objects by name, association or coordinate position

* Export and share a specific view of the sky map

* Informative pop-ups over each plot for quick browsing

<br>
# Data

The resource incorporates high-energy survey images and catalog information generated with Python scripts. We are currently using data from the [Fermi Large Area Telescope (Fermi-LAT)](http://fermi.gsfc.nasa.gov/), specifically the 3FGL and 2FHL catalogs.

We will soon add survey images from the [Planck satellite](http://www.esa.int/Our_Activities/Space_Science/Planck) to the website. We also plan on implementing the [High Energy Stereoscopic System (H.E.S.S)](https://www.mpi-hd.mpg.de/hfm/HESS/) Galactic Plane survey upon its public release.

<br>
# Implementation

* The sphere interface was created and the maps were masked over using the [Aladin Lite](http://aladin.u-strasbg.fr/aladin.gml) tool.

* The [Gammapy](http://docs.gammapy.org/en/latest/) and [Astropy](http://www.astropy.org/) Python packages were used to make scripts that generate catalog and map data.

* The architecture of our static webpage is organized with the [Angular 2](https://angular.io/) framework. Using Angular, we've compiled the site into a single-page app.

<br>
# Status

Our website is a new project, having been deployed very recently in early June 2016.

We have plans for many further implementations for the portal, including visualizations such as Python-generated light curves.

<br>
# Join Us!

We hope to collaborate with others to expand the content of our website.

If you would like to contribute data or code, or simply give us feedback and feature requests, contact [Christoph Deil](https://github.com/cdeil) or [Arjun Voruganti](https://github.com/vorugantia). We would greatly appreciate it!

<br>
## Acknowledgements

* Centre de Données astronomiques de Strasbourg (CDS) for producing and hosting HIPS images, and developing the Aladin Lite client

* GitHub Pages for hosting our website

If you like gamma-sky.net, you might also like the following other projects:

* [Fermi-LAT 3FGL Catalog - Interactive Table](http://fermi.gsfc.nasa.gov/ssc/data/access/lat/4yr_catalog/3FGL-table/) by [Daniel Kocevski](https://github.com/dankocevski)
* [SNRCat](http://www.physics.umanitoba.ca/snr/SNRcat/)
* [TeVCat2](http://tevcat2.uchicago.edu/) by Scott Wakely and Deirdre Horan
* [Chromoscope](http://www.chromoscope.net/)
* [ASDC ASI](http://www.asdc.asi.it/) resources like [fermi3fgl](http://www.asdc.asi.it/fermi3fgl/) and [tgevcat](http://www.asdc.asi.it/tgevcat/)


# Introduction

The webpage presents gamma-ray data (mostly images and catalog) as well as other multi-wavelength data that is useful to investigate and understand the gamma-ray data.

What the site contains at the moment is just a starting point. If you have an idea for data we should add, please contact us, or even collaborate and add it with us!

Currently, gamma-sky.net contains the following image and catalog data:

# Images

Survey images are prepared in [HIPS](http://aladin.u-strasbg.fr/hips/) format.
CDS is providing [300+ survey images in HIPS format](http://aladin.u-strasbg.fr/hips/list).

The main image we display at the moment is a [Fermi-LAT color image](http://alasky.u-strasbg.fr/Fermi/Color/):
* Best pixel size of 0.014 deg
* RGB in energy bands R=0.3-1GeV, G=1-3GeV, B=3-300GeV

In the toolbox drop down labeled "Base image layer", we currently display these additional surveys:

* [Planck R2 LFI Color 30-44-70 GHz](http://alasky.u-strasbg.fr/PLANCK/R2/LFI_Color_30_44_70)
* [Planck R1 HFI Color 353-545-857 GHz](http://alasky.u-strasbg.fr/PLANCK/HFIColor353-545-857)
* [Planck R2 HFI Color 353-545-857 GHz](http://alasky.u-strasbg.fr/PLANCK/R2/HFI_Color_353_545_857)
* [Haslam 408 (radio)](http://alasky.u-strasbg.fr/Haslam408)
* [Spitzer GLIMPSE360](http://www.spitzer.caltech.edu/glimpse360/aladin/data)
* [IRIS Band 4-100um](http://cade.irap.omp.eu/documents/Ancillary/4Aladin/IRIS_4)
* [CGPS-VGPS CONT](http://cade.irap.omp.eu/documents/Ancillary/4Aladin/CGPS_VGPS_CONT/)
* [AKARI 90um](http://cade.irap.omp.eu/documents/Ancillary/4Aladin/AKARI_WideS)

(Note: some of the links may be broken.)

You're welcome to request for another survey to be added to the website. As a start, you can look through CDS' HiPS database mentioned above.

# Catalogs

See http://gamma-sky.net/cat

## Fermi-LAT

* [LAT 4-year Point Source Catalog (3FGL)](http://fermi.gsfc.nasa.gov/ssc/data/access/lat/4yr_catalog/)
* [Second Fermi-LAT Catalog of High-Energy Sources (2FHL)](http://fermi.gsfc.nasa.gov/ssc/data/access/lat/2FHL/)

## SNRcat

* [SNRcat](http://www.physics.umanitoba.ca/snr/SNRcat/) catalog (accessed 2015-02-08)

## TeV source catalog

At the moment the TeV source catalog we show it the TeGeV Catalogue @ ASDC (v2, July 2015) (http://www.asdc.asi.it/tgevcat/), processed using the script [here]https://github.com/gammapy/gammapy-extra/blob/master/datasets/catalogs/make_tegev.py).

We're not using TeVCat (http://tevcat.uchicago.edu/) because it's not openly available for download and we want all data shown on gamma-sky.net to be openly available.

Yet another TeV catalog: http://www.ritsumei.ac.jp/~morim/TeV-catalog/index.html

We're considering making a new open TeV catalog, seeding it with the ASDC catalog and another catalog we've been assembling for the HESS Galactic plane survey. If you're interested in this or have questions or comments, let us know at https://github.com/gammapy/gamma-sky/issues/33 or via email.

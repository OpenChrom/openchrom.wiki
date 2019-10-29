This page provides you with some information how to detect peaks using OpenChrom and AMDIS.
# Peak detection and deconvolution via AMDIS

In cases where complex mixtures have been analyzed with a chromatographic technique it is most likely that you encounter numerous overlapping peaks in your chromatograms. If you are only interested in a few, well separated compounds you are very lucky. But if you are seeking to elucidate most or all of the compounds in your samples you have to apply some kind of deconvolution on your data. In case of nominal mass GC/MS the free software AMDIS is the most widely used deconvolution tool, not only because it has been available for a long time, but also because it can read many different vendor formats and works well together with the library search software NIST MS Search.

http://chemdata.nist.gov/dokuwiki/doku.php?id=chemdata:amdis
http://chemdata.nist.gov/dokuwiki/doku.php?id=chemdata:ms-search

OpenChrom has an AMDIS connector implemented, which allows to utilze the deconvolution algorithm of AMDIS for single measurements and for batch-processing of multiple files.

How to get it to work, is shown in the following steps:

Please download and install AMDIS on your computer first:
https://chemdata.nist.gov/dokuwiki/doku.php?id=chemdata:downloads:start

Linux users
It’s possible to install AMDIS under Linux using WineHQ:
https://www.winehq.org


## Settings

AMDIS offers many settings. Please play with AMDIS to find a settings set that suits your needs.

![settings](pics/amdis-01.png)

In order to use the AMDIS deconvolution from within OpenChrom the path to the executable AMDIS32$.exe and to a folder for temporary results has to be set in the according “Preferences” dialog (Menu > Window > Preferences >Chromatography/Spectrometry > Peak Detector > AMDIS Peak Detector). The preferences dialog within OpenChrom allows to set further parameters for the deconvolution process, most of which should be familiar to the proficient AMDIS users, as they can also be set directly in AMDIS. Note, that the parameter set in OpenChrom will override the parameters set directly in AMDIS. The parameters not adjustable in OpenChrom will be fetched from the settings within AMDIS (e.g. the very handy “filter” settings).

For those not proficient with AMDIS yet, it is strongly recommended to consult the AMDIS documentation to learn about the various parameters influencing the deconvolution performance.

https://www.nist.gov/document-3167

## Peak detection

If everything is set, OpenChrom can be used to retrieve peaks from AMDIS.

![peak-detection](pics/amdis-02.png)

![peak-detection](pics/amdis-03.png)

![peak-detection](pics/amdis-04.png)


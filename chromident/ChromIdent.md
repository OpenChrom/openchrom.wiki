ChromIdent is a tool for Matching and Identification of Chromatograms.
It can be used for direct comparison or matching against a chromatogram/ peak library. A Library needs to be build first with measurements of known compounds. After that, a chromatogram of an unknown specimen can be searched against the library to identify similarities to chromatograms and peaks already stored in the library.

---

ChromIdent is a commercial OpenChrom extension. A license and download can be requested [here](https://lablicate.com/marketplace/extensions/chromident).

---

# Preprocessing

ChromIdent uses chromatographic peak information to calculate similarities between chromatograms.
Therefore, for every chromatogram, first a [peak detection](https://github.com/OpenChrom/openchrom/wiki/Peak-Detection) is required. For this data set, we use the [MCR-AR Peak Detector](https://github.com/OpenChrom/openchrom/wiki/mcr-ar/MCR-AR).

## Peak Detection and Peak Area Calculation

![pics/empty-chromatogram.png](pics/empty-chromatogram.png)

![pics/mcr-ar-peak-detection.png](pics/mcr-ar-peak-detection.png)

![pics/mcr-ar-settings.png](pics/mcr-ar-settings.png)

![pics/chromatogram-with-peaks.png](pics/chromatogram-with-peaks.png)

After the peak detection, peak areas need to be  integrated.

![pics/peak-integration.png](pics/peak-integration.png)

## Peak Filtering Based on Peak's S/N Ratio

To de-noise the result a bit, it is advisable to do some peak filtering.

![pics/peak--sn-filter.png](pics/peak-sn-filter.png)

![pics/peak--sn-filter-settings.png](pics/peak-sn-filter-settings.png)

![pics/filtered-chromatogram.png](pics/filtered-chromatogram.png)

## Peak Identification

This step is not necessarily required. Nevertheless, peak identification is performed for this data set for illustration purposes on how peak annotations are handled within ChromIdent.

For this data set, [peak identification via the NIST Mass Spectral Library]() is used.

# Direct Chromatogram Comparison

ChromIdent is able to perform powerful chromatogram matches against a chromatogram library but provides a direct comparison mode as well.

![pics/chromident-match-green.png](pics/chromident-match-green.png)

![pics/chromident-match-orange.png](pics/chromident-match-orange.png)

![pics/chromident-match-red.png](pics/chromident-match-red.png)

# Building a Database


 
 
 



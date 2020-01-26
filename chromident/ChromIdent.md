ChromIdent is a tool for Matching and Identification of Chromatograms.

It can be used for direct chromatogram-chromatogram comparison or matching against a chromatogram/ peak library. For the latter, a Library needs to be build first with measurements of known compounds. After that, a chromatogram of an unknown specimen can be searched against the library to identify similarities to chromatograms and peaks already stored in the library.

---

ChromIdent is a commercial OpenChrom extension. A license and download link can be requested [here](https://lablicate.com/marketplace/extensions/chromident).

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

Peaks and integrated areas are available now and visualized in the chromatogram area and the [peak list view](https://github.com/OpenChrom/openchrom/wiki/List-of-Views).

## Peak Filtering Based on Peak's S/N Ratio

To de-noise the result a bit, it is advisable to do some peak filtering.

![pics/peak--sn-filter.png](pics/peak-sn-filter.png)

![pics/peak--sn-filter-settings.png](pics/peak-sn-filter-settings.png)

![pics/filtered-chromatogram.png](pics/filtered-chromatogram.png)

## Peak Identification

This step is not necessarily required. Nevertheless, peak identification is performed for this data set for illustration purposes on how peak annotations are handled within ChromIdent.

For this data set, [peak identification via the NIST Mass Spectral Library](https://github.com/OpenChrom/openchrom/wiki/Peak-Identification-NIST) is used.

# Direct Chromatogram Comparison

ChromIdent is able to perform powerful chromatogram matches against a chromatogram library but provides a direct comparison mode as well.

![pics/chromatogram-match-red-01.png](pics/chromatogram-match-red-01.png)

![pics/chromatogram-match-red-02.png](pics/chromatogram-match-red-02.png)

![pics/chromatogram-match-orange-01.png](pics/chromatogram-match-orange-01.png)

![pics/chromatogram-match-orange-02.png](pics/chromatogram-match-orange-02.png)

![pics/chromatogram-match-green-01.png](pics/chromatogram-match-green-01.png)

![pics/chromatogram-match-green-02.png](pics/chromatogram-match-green-02.png)

# Interpretation of Results

![pics/match-explained-results.png](pics/match-explained-results.png)

The *Results* view explains the match quality numerically. It contains a table with multiple columns and rows. Every row represents one matched *Sample*. Every sample row is a summary of all *Origins* that constitute to this sample (for an explanation of terms, please take a look at [the terminology section](#Terminology)).

Columns:

0. **Union**
    The union score is calculated over all peaks from **query** and **matched**/ **library** chromatogram. It is a good overall match quality measure.
0. **Forward**
    The forward score is calculated over all peaks from the **query** chromatogram.
0. **Intersection**
0. **Reverse**
0. **Marker Peaks**
0. **Ambiguous Peaks**
0. **Unidentified Peaks**

**Careful:** Columns should show a tooltip displaying the total number of peaks that were considered for score calculation. **The lower this number, the less meaningful is the score.**

# Building a Database

# User Interface

## [List of Views](List-of-Views)

# Terminology

0. **Origin**
    The source of a chromatogram, for example a data file.
0. **Sample**
    An analytical meaningful unit, for example a *Species*. Can consist of multiple *Origins*, for example if multiple replicates have been measured for the same species.


 
 
 



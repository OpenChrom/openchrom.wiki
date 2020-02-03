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

## Results View

![pics/match-explained-results.png](pics/match-explained-results.png)

The *Results* view explains the match quality numerically. It contains a table with multiple columns and rows. Every row represents one matched *Sample*. Every sample row is a summary of all *Origins* that constitute to this sample (for an explanation of terms, please take a look at [the terminology section](#Terminology)).

Columns:

0. **Union**
    The union score is calculated over all peaks from **query** and *Match Source*. It is a good overall match quality measure.
0. **Forward**
    The forward score is calculated over all peaks from the **query** chromatogram.
0. **Intersection**
    The intersection score is calculated over all peaks that match.
0. **Reverse**
    The reverse score is calculated over all peaks from the **matched**/**library** chromatogram.
0. **Marker Peaks**
    Only meaningful when matching against a reasonable large library. It is the number of peaks, that have been identified exclusively for one sample only.
0. **Ambiguous Peaks**
    Only meaningful when matching against a reasonable large library. It is the number of peaks, that have been identified in more than one distinct sample.
0. **Unidentified Peaks**
    The number of peaks in the query chromatogram that could not match to any peaks in the *Match Source*.

Union, Forward, Intersection and Reverse scores are in the range of 0 to 100.

**Careful:** Columns should show a tooltip displaying the total number of peaks that were considered for score calculation. **The lower this number, the less meaningful is the score.**

## Peak List
The *Peak List* view contains a table with all *Query Peaks* and all *Library Peaks*. Every row contains one peak (match). If the according peak could be matched, the row can be expanded. In this case, the root element is the *Query Peak*. Rows on the first expansion level show matched Library Peaks. The row on the next expansion level shows all Reference Peaks grouped into this Library Peak.

## Scan Compare
The *Scan Compare* view shows the *Query Peak*'s mass spectrum (red, upper side) and the *Library Peak*'S mass spectrum (black, lower side).

## Examples

### Identifying a Compound Mixture Against a Library of Pure Compounds

### Identifying a Compound Mixture Against a Library of Compounds Mixtures

# Building a Database

# User Interface

## [List of Views](List-of-Views)

# Terminology

0. **Match Source**
    Either a single chromatogram or a library. 
0. **Origin**
    The source of a chromatogram, for example a data file.
0. **Sample**
    An analytical meaningful unit, for example a *Species*. Can consist of multiple *Origins*, for example if multiple replicates have been measured for the same species.
0. **Query Chromatogram** 
    A chromatogram that is matched against a *Match Source*.
0. **Query Peak**
    A *Query Chromatograms*'s peak.
0. **Library Peak**
    A peak already contained in the library.
0. **Reference Peak**
    A Peak that has been assigned to a *Library Peak*. A *Library Peak* may contain multiple *Reference Peak*s but only one from each Origin.
 
 



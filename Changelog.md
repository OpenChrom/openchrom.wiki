# 1.4.0
## 202106171904
* Added support for color compensated real-time PCR data and corrected the X axis label for PCR charts. [ChemClipse#625](https://github.com/eclipse/chemclipse/issues/625)
* Improved support for meta methods. [ChemClipse#635](https://github.com/eclipse/chemclipse/issues/635)
* Fixed the zeroset to use the global minimum signal for WSD chromatograms. [ChemClipse#632](https://github.com/eclipse/chemclipse/issues/632)
* Added a `delete peak` button to the peak/scan list. [ChemClipse#628](https://github.com/eclipse/chemclipse/issues/628)

## 202106080414
* Added support for [.gaml](http://www.gaml.org/) files containing LC/GC-CSD/MSD/WSD, NMR or FT-IR data. [OpenChrom#113](https://github.com/OpenChrom/openchrom/pull/113)
* Fixed the unit for IR spectra. [ChemClipse#621](https://github.com/eclipse/chemclipse/pull/621)
* Enabled the `Molecule` view by default. [ChemClipse#619](https://github.com/eclipse/chemclipse/issues/619)
* Improved editing of ISTD and classifiers in the `Peak/Scan List`. [ChemClipse#622](https://github.com/eclipse/chemclipse/issues/622)
* Fixed potential crashes in the CSV reader (MSD). [ChemClipse#624](https://github.com/eclipse/chemclipse/issues/624)

## 202105271247

* Fixed peak integration for WSD chromatograms. [ChemClipse#620](https://github.com/eclipse/chemclipse/issues/620)
* Fixed the NMR perspective not resetting properly. [OpenChrom#110](https://github.com/OpenChrom/openchrom/pull/110)
* Added read support for the `.mz5` file format. [OpenChrom#111](https://github.com/OpenChrom/openchrom/pull/111)
* Fixed the molecule view being disabled by default. [ChemClipse#619](https://github.com/eclipse/chemclipse/issues/619)
* Added support for profiles inside process methods. [ChemClipse#617](https://github.com/eclipse/chemclipse/issues/618)
* Fixed ruler mode in the chromatogram overlay disturbing the other modes. [ChemClipse#616](https://github.com/eclipse/chemclipse/issues/616)
* Added chromatogram overlay hotkeys to the integrated help system. [ChemClipse#613](https://github.com/eclipse/chemclipse/pull/613)
* Added a right-click menu entry to refresh the `Data Explorer`. ​[ChemClipse#610](https://github.com/eclipse/chemclipse/pull/610)
* Added icons for `Data Explorer` file/folder open with right-click actions. ​[ChemClipse#610](https://github.com/eclipse/chemclipse/pull/610)
* Added support for HPLC-DAD instrument files in the `.arw` format. [ChemClipse#611](https://github.com/eclipse/chemclipse/issues/611)
* Fixed shifting Y-axis in a chromatogram overlay changes the x-axis units. [ChemClipse#606](https://github.com/eclipse/chemclipse/issues/606)/[OpenChrom#109](https://github.com/OpenChrom/openchrom/issues/109)
* Increased the limits for highest and lowest setting on the High/Low Pass Peaks filter. [ChemClipse#605](https://github.com/eclipse/chemclipse/issues/605)
* Increased the limits for highest and lowest setting on the High/Low Pass Ions filter. [ChemClipse#604](https://github.com/eclipse/chemclipse/issues/604)
* Added support to remember the table width in the user preferences. [ChemClipse#596](https://github.com/eclipse/chemclipse/issues/596)
* Added a `Close` and `Close All` entry to the `File` menu. [ChemClipse#600](https://github.com/eclipse/chemclipse/pull/600)
* Fixed `Project Explorer` being used twice. Renamed to `Workspace`. [ChemClipse#597](https://github.com/eclipse/chemclipse/pull/597)
* Fixed `Welcome` and `Logging` perspectives not resetting properly ​[ChemClipse#598](https://github.com/eclipse/chemclipse/pull/598)
* Added a dialog reminding the user that a restart is required when installing assets. [ChemClipse#595](https://github.com/eclipse/chemclipse/issues/595)
* Added support to reset mappings in the `Chromatogram Overlay`. [SWTChart#235](https://github.com/eclipse/swtchart/issues/235)

## 20210513
# 1.5.0
## 20230311
* Time Ranges Chart - add a point selection position marker [ChemClipse#1337](https://github.com/eclipse/chemclipse/issues/1337)
* Fixed a null chromatogram crashing the whole batch process [ChemClipse#1336](https://github.com/eclipse/chemclipse/issues/1336)
* Code cleanup [ChemClipse#1335](https://github.com/eclipse/chemclipse/issues/1335)
* Downgrade Apache Commons CSV to 1.8 again [ChemClipse#1334](https://github.com/eclipse/chemclipse/issues/1334)
* Avoid Orbit to speed up target platform resolution [ChemClipse#1333](https://github.com/eclipse/chemclipse/issues/1333)
* Retention Index Calculator - store index entries in chromatogram [ChemClipse#1332](https://github.com/eclipse/chemclipse/issues/1332)
* Update Tycho and downgrade Maven [ChemClipse#1331](https://github.com/eclipse/chemclipse/issues/1331)
* Enable unit tests that used unavailable file format converters [ChemClipse#1330](https://github.com/eclipse/chemclipse/issues/1330)
* Fixed molecule view not preferring offline services [ChemClipse#1329](https://github.com/eclipse/chemclipse/issues/1329)
* Added icons for library metadata parts [ChemClipse#1328](https://github.com/eclipse/chemclipse/issues/1328)

## 20230303
* IPreferenceSupplier - get/put [OpenChrom#348](https://github.com/OpenChrom/openchrom/issues/348)
* Mol Weight Calculator - also calculate the formula [OpenChrom#347](https://github.com/OpenChrom/openchrom/issues/347)
* Support for Raman scattering signals [ChemClipse#1325](https://github.com/eclipse/chemclipse/issues/1325)
* Time Ranges Chart - enable previous/next time range via keys [ChemClipse#1324](https://github.com/eclipse/chemclipse/issues/1324)
* Literature Part - add search bar and DOI link [ChemClipse#1323](https://github.com/eclipse/chemclipse/issues/1323)
* Processor System Settings (Targets Part) [ChemClipse#1322](https://github.com/eclipse/chemclipse/issues/1322)
* Time Ranges Chart - add point selection option [ChemClipse#1321](https://github.com/eclipse/chemclipse/issues/1321)
* Retention Index Settings Support [ChemClipse#1320](https://github.com/eclipse/chemclipse/issues/1320)
* Open Chromatography Binary - System Settings [ChemClipse#1319](https://github.com/eclipse/chemclipse/issues/1319)
* IPreferenceSupplier - add default methods to get/put values [ChemClipse#1318](https://github.com/eclipse/chemclipse/issues/1318)
* Identification Target - enable Drag & Drop support [ChemClipse#1317](https://github.com/eclipse/chemclipse/issues/1317)
* Peak Filter - delete peaks by trace [ChemClipse#1316](https://github.com/eclipse/chemclipse/issues/1316)
* Intensity Cut Off Filter for chromatograms [ChemClipse#1314](https://github.com/eclipse/chemclipse/issues/1314)
* Chromatogram Export *.ocb - improve peak validation [ChemClipse#1313](https://github.com/eclipse/chemclipse/issues/1313)
* Enabled default Eclipse themes [ChemClipse#1312](https://github.com/eclipse/chemclipse/issues/1312)
* IChromatogram TSD/ISD - set file via import converter [ChemClipse#1311](https://github.com/eclipse/chemclipse/issues/1311)
* Localized Chromatogram Filters [ChemClipse#1310](https://github.com/eclipse/chemclipse/issues/1310)

## 20230224
* Support for LC-Raman and GC-FTIR models [OpenChrom#346](https://github.com/OpenChrom/openchrom/issues/346)
* Remove MS constraint from the CDK implementation [OpenChrom#345](https://github.com/OpenChrom/openchrom/issues/345)
* Quantitation - compensate result [OpenChrom#344](https://github.com/OpenChrom/openchrom/issues/344)
* Improvements - Chromatogram Report (*.csv) enhancement [OpenChrom#341](https://github.com/OpenChrom/openchrom/issues/341)
* Small maintenance on CDK / OPSIN integration [OpenChrom#340](https://github.com/OpenChrom/openchrom/issues/340)	
* Add detector/model support for LC-Raman and GC-FTIR [ChemClipse#1309](https://github.com/eclipse/chemclipse/issues/1309)
* Classifier (Assign) - add option use best match [ChemClipse#1308](https://github.com/eclipse/chemclipse/issues/1308)
* Flip English and German translation for CSD Peak Detector [ChemClipse#1307](https://github.com/eclipse/chemclipse/issues/1307)
* Library Collector *.msl [ChemClipse#1306](https://github.com/eclipse/chemclipse/issues/1306)
* Add back "Export Table Selection" [ChemClipse#1305](https://github.com/eclipse/chemclipse/issues/1305)
* Localized org.eclipse.chemclipse.chromatogram.csd.* [ChemClipse#1304](https://github.com/eclipse/chemclipse/issues/1304)
* Peak Filter - add a peak filter to remove unverified targets [ChemClipse#1303](https://github.com/eclipse/chemclipse/issues/1303)
* Identification Target - refactor manually verified [ChemClipse#1302](https://github.com/eclipse/chemclipse/issues/1302)
* Localized Support UI [ChemClipse#1301](https://github.com/eclipse/chemclipse/issues/1301)
* Added a new interface for detector neutral library identification [ChemClipse#1300](https://github.com/eclipse/chemclipse/issues/1300)

## 20230217
* Fixed a crash in `.mzML` reading when the sample is not defined. [ChemClipse#1274](https://github.com/eclipse/chemclipse/pull/1274)
* Fixed a crash in the time range dialog. [ChemClipse#1275](https://github.com/eclipse/chemclipse/issues/1275)
* Fixed a regression where processor quick access toolbar icons were missing. [ChemClipse#1277](https://github.com/eclipse/chemclipse/issues/1277)
* Fixed adding header data via UI working. [ChemClipse#1296](https://github.com/eclipse/chemclipse/pull/1296)
* Added missing German translation to the charting. [SWTChart#339](https://github.com/eclipse/swtchart/pull/339)
* Added a button to the Targets view to open the corresponding [PubChem](https://pubchem.ncbi.nlm.nih.gov/) entry in a browser. [ChemClipse#1298](https://github.com/eclipse/chemclipse/pull/1298)
* Sort the separation column index markers. [ChemClipse#1299](https://github.com/eclipse/chemclipse/issues/1299)
* Automatically update edit history when editing Chromatograms. [ChemClipse#1297](https://github.com/eclipse/chemclipse/pull/1297)
* Added experimental support for a ChemStation like weighted quadratic regression. [ChemClipse#1293](https://github.com/eclipse/chemclipse/issues/1293)
* Added molecule image from [Wikidata](https://www.wikidata.org/) and PubChem. [ChemClipse#1286](https://github.com/eclipse/chemclipse/pull/1286) [ChemClipse#1288](https://github.com/eclipse/chemclipse/pull/1288) [ChemClipse#1290](https://github.com/eclipse/chemclipse/pull/1290)
* Added in-app documentation to the Targets part including hotkeys. [ChemClipse#1291](https://github.com/eclipse/chemclipse/pull/1291)
* Added German translation to Peak Integrator Trapezoid. [ChemClipse#1281](https://github.com/eclipse/chemclipse/pull/1281)
* Added an option to label targets in the PCA view by both substance name and CAS registry number. [ChemClipse#1279](https://github.com/eclipse/chemclipse/issues/1279)
* Added support for sequences of UV-Vis chromatograms in `.AnIML` format and improved compatibility. [OpenChrom#339](https://github.com/OpenChrom/openchrom/pull/339) 

## 20230203
* First Derivative Settings WSD - fix translation [ChemClipse#1273](https://github.com/eclipse/chemclipse/pull/1273)
* HPLC-DAD - create a wavelength remover filter [ChemClipse#1272](https://github.com/eclipse/chemclipse/pull/1272)
* Added mzXML metadata and an integration test case [ChemClipse#1271](https://github.com/eclipse/chemclipse/pull/1271)
* Compound Quant Editor - the editor crashes [ChemClipse#1270](https://github.com/eclipse/chemclipse/pull/1270)
* Add mzData 1.04 and metadata support with integration tests [ChemClipse#1269](https://github.com/eclipse/chemclipse/pull/1269)
* Fixed inconsistent language settings [ChemClipse#1268](https://github.com/eclipse/chemclipse/pull/1268)
* Removed unrelated entries from the import/export file menu  [ChemClipse#1267](https://github.com/eclipse/chemclipse/pull/1267)
* File Import/Export contain unrelated entries [ChemClipse#1266](https://github.com/eclipse/chemclipse/pull/1266)
* Added a message that changing language requires a restart [ChemClipse#1264](https://github.com/eclipse/chemclipse/pull/1264)
* Added read support for mzML metadata [ChemClipse#1263](https://github.com/eclipse/chemclipse/pull/1263)
* Added read support for legacy mzML 1.0 [ChemClipse#1262](https://github.com/eclipse/chemclipse/pull/1262)
* Open Chromatography Binary - validate peaks on export [ChemClipse#1260](https://github.com/eclipse/chemclipse/pull/1260)
* Localized the First Derivative peak detector [ChemClipse#1259](https://github.com/eclipse/chemclipse/pull/1259)

## 20230127
* Refactor Retention Index Selector [ChemClipse#1258](https://github.com/eclipse/chemclipse/pull/1258)
* Added Drag & Drop to the Chromatogram Batch Editor [ChemClipse#1257](https://github.com/eclipse/chemclipse/pull/1257)
* Fixed chromatogram help only working when the chart was clicked prior [ChemClipse#1256](https://github.com/eclipse/chemclipse/pull/1256)
* Colors - add color schemes and refactor [ChemClipse#1255](https://github.com/eclipse/chemclipse/pull/1255)
* Fixed a resource leak in mass spectrum overlay [ChemClipse#1253](https://github.com/eclipse/chemclipse/pull/1253)
* Resource leak when quitting with open MALDI mass spectra [ChemClipse#1252](https://github.com/eclipse/chemclipse/pull/1252)
* Added a Pseudo Gel view [ChemClipse#1251](https://github.com/eclipse/chemclipse/pull/1251)
* SWT Resource was not properly disposed [SWTChart#329](https://github.com/eclipse/swtchart/pull/329)
* Series Legend - add an option to keep the original description [SWTChart#328](https://github.com/eclipse/swtchart/pull/328)
* Series Mapper - add a dynamic option to assign the settings [SWTChart#327](https://github.com/eclipse/swtchart/pull/327)
* Add Code of Conduct and Notice information [SWTChart#326](https://github.com/eclipse/swtchart/pull/326)


## 20230120
* Fixed the calculation of the quadratic equation. [ChemClipse#1236](https://github.com/eclipse/chemclipse/issues/1236)
* Fixed bad performance of large PCA feature tables. [ChemClipse#1238](https://github.com/eclipse/chemclipse/pull/1238)
* Fixed a crash in Chromatogram Peak Chart. [ChemClipse#1242](https://github.com/eclipse/chemclipse/issues/1242)
* Fixed a crash when saving as `.ocb` with invalid peaks. [ChemClipse#1246](https://github.com/eclipse/chemclipse/issues/1246)
* Fixed a crash when chart labels are empty. [SWTChart#325](https://github.com/eclipse/swtchart/pull/325)
* Fixed perspective and view switcher showing unlocalized strings [ChemClipse##1250](https://github.com/eclipse/chemclipse/pull/1250)
* Added specific types to map GC-IMS, GCxGC etc. [OpenChrom#337](https://github.com/OpenChrom/openchrom/issues/337) [ChemClipse#1241](https://github.com/eclipse/chemclipse/issues/1241)
* Added a workaround for the file dialog on Windows not setting the initial directory. [ChemClipse#1234](https://github.com/eclipse/chemclipse/pull/1234)

## 20230111
* Peak Detector / Review UI - show/hide peaks [OpenChrom#336](https://github.com/OpenChrom/openchrom/issues/336)
* Template Peak Detector - reference based on Retention Index [OpenChrom#335](https://github.com/OpenChrom/openchrom/issues/335)
* Template Peak Detector - mixed normal and reference identifier [OpenChrom#334](https://github.com/OpenChrom/openchrom/issues/334)
* Quantitation Bundle - refactor bundle name [OpenChrom#333](https://github.com/OpenChrom/openchrom/issues/333)
* Rename CDK Identifier Bundle [OpenChrom#332](https://github.com/OpenChrom/openchrom/issues/332)
* CSV Report - peak width in minutes instead of milliseconds [OpenChrom#331](https://github.com/OpenChrom/openchrom/issues/331)
* Chromatogram Editor - update after executing the process method [ChemClipse#1233](https://github.com/eclipse/chemclipse/issues/1233)
* Peak Detector / Review UI - show/hide peaks [ChemClipse#1232](https://github.com/eclipse/chemclipse/issues/1232)
* Fixed chromatogram chart using incompatible display types [ChemClipse#1231](https://github.com/eclipse/chemclipse/issues/1231)
* ChromatogramSelectionMSD cannot be cast to IChromatogramSelectionWSD [ChemClipse#1230](https://github.com/eclipse/chemclipse/issues/1230)
* Fixed unzoom when holding Chromatogram scrollbar with Targets part open [ChemClipse#1229](https://github.com/eclipse/chemclipse/issues/1229)
* IPreferenceStore - use setValue instead of putValue [ChemClipse#1228](https://github.com/eclipse/chemclipse/issues/1228)
* Quantitation References - validation [ChemClipse#1227](https://github.com/eclipse/chemclipse/issues/1227)
* Targets Part - display retention time column correctly [ChemClipse#1226](https://github.com/eclipse/chemclipse/issues/1226)
* Localize part of org.eclipse.chemclipse.ux.extension.xxd.ui [ChemClipse#1225](https://github.com/eclipse/chemclipse/issues/1225)
* Refactor Series Settings Mapper [ChemClipse#1224](https://github.com/eclipse/chemclipse/issues/1224)
* Quantitation Bundle - refactor bundle name [ChemClipse#1223](https://github.com/eclipse/chemclipse/issues/1223)
* Generalize - peak quantitation support [ChemClipse#1222](https://github.com/eclipse/chemclipse/issues/1222)
* Peak /Scan List - indicate that the width is displayed in minutes [ChemClipse#1221](https://github.com/eclipse/chemclipse/issues/1221)
* Chromatogram Scan/Peak Label Editor - add RT & RI [ChemClipse#1220](https://github.com/eclipse/chemclipse/issues/120)
* Flavor Marker Part - show literature in a styled editor [ChemClipse#1219](https://github.com/eclipse/chemclipse/issues/1219)
* PCA - indicate creating feature data matrix [ChemClipse#1217](https://github.com/eclipse/chemclipse/issues/1217)
* Fixed Axis title font not getting disposed [SWTChart#323](https://github.com/eclipse/swtchart/issues/323)
* Fixed test charts not getting disposed [SWTChart#322](https://github.com/eclipse/swtchart/issues/322)
* Series Mapping - handle export dialog modifications [SWTChart#321](https://github.com/eclipse/swtchart/issues/321)
* Extended Menu - pie charts bulk color / description editing [SWTChart#320](https://github.com/eclipse/swtchart/issues/320)
* Refactor Series Settings Mapper [SWTChart#319](https://github.com/eclipse/swtchart/issues/319)
* Compress - fix Null Pointer Exception [SWTChart#318](https://github.com/eclipse/swtchart/issues/318)

## 20221216
* Harmonize SeparationColumnType and RetentionIndexType [OpenChrom#330](https://github.com/OpenChrom/openchrom/issues/330)
* Added an option to label peaks/scans with numbers [ChemClipse#1216](https://github.com/eclipse/chemclipse/issues/1216)
* Added back the HTML help viewer [ChemClipse#1215](https://github.com/eclipse/chemclipse/issues/1215)
* Updated to Eclipse 2022-12 [ChemClipse#1213](https://github.com/eclipse/chemclipse/issues/1213)
* Renamed hidden home folder directory name [ChemClipse#1211](https://github.com/eclipse/chemclipse/issues/1211)
* PCA - import sample template [ChemClipse#1210](https://github.com/eclipse/chemclipse/issues/1210)
* Update to Eclipse 2022-12 [SWTChart#317](https://github.com/eclipse/swtchart/issues/317)
* Fixed CircularSeries#getPieSliceFromPosition not using the Y axis position [SWTChart#314](https://github.com/eclipse/swtchart/issues/314)
* Added an application defined data object associated with each slice [SWTChart#313](https://github.com/eclipse/swtchart/issues/313)
* Chart Options - static final [SWTChart#309](https://github.com/eclipse/swtchart/issues/309)
* Make getPixelCoordinate(...) a public method [SWTChart#307](https://github.com/eclipse/swtchart/issues/307)

## 20221202
* Template Detector / Identifier - allow negative start / stop coordinates [OpenChrom#328](https://github.com/OpenChrom/openchrom/issues/328)
* Peak Detector / Review - add a delta retention time to prevent replacing the wrong peak [OpenChrom#326](https://github.com/OpenChrom/openchrom/issues/326)
* Peak Detector / Review UI - focus on relevant peaks [OpenChrom#325](https://github.com/OpenChrom/openchrom/issues/325)
* Added an .mzMLb integration test [OpenChrom#324](https://github.com/OpenChrom/openchrom/issues/324)
* Review isPeakRelevant() method [OpenChrom#323](https://github.com/OpenChrom/openchrom/issues/323)
* Added a small .mz5 test case [OpenChrom#322](https://github.com/OpenChrom/openchrom/issues/322)
* Fixed .mzDB [OpenChrom#321](https://github.com/OpenChrom/openchrom/issues/321)
* Fixed missing execute icon in NMR view [OpenChrom#320](https://github.com/OpenChrom/openchrom/issues/320)
* Removed the Chromatogram Overview default chart title [ChemClipse#1208](https://github.com/eclipse/chemclipse/issues/1208)
* Chromatogram Statistics Part - add additional values [ChemClipse#1207](https://github.com/eclipse/chemclipse/issues/1207)
* Add a chromatogram statistics part [ChemClipse#1206](https://github.com/eclipse/chemclipse/issues/1206)
* Chromatogram Target Labels - select the n-highest peaks [ChemClipse#1205](https://github.com/eclipse/chemclipse/issues/1205)
* Peak Quantitation List - sort quantitation results [ChemClipse#1204](https://github.com/eclipse/chemclipse/issues/1204)
* ChromatogramPeakChart - improve the updatePeaks function [ChemClipse#1202](https://github.com/eclipse/chemclipse/issues/1202)
* Improve Basic Peak Models [ChemClipse#1201](https://github.com/eclipse/chemclipse/issues/1201)
* Chromatogram Overlay - lock zoom and focus selection [ChemClipse#1200](https://github.com/eclipse/chemclipse/issues/1200)
* LibraryField - add options [ChemClipse#1199](https://github.com/eclipse/chemclipse/issues/1199)
* GTK ComboViewer Background [ChemClipse#1198](https://github.com/eclipse/chemclipse/issues/1198)
* Fixed Feedback view not getting highlighted on error [ChemClipse#1197](https://github.com/eclipse/chemclipse/issues/1197)
* Peak/Scan List - delete scan targets is broken [ChemClipse#1196](https://github.com/eclipse/chemclipse/issues/1196)
* Time Range Input - enable autocomplete [ChemClipse#1195](https://github.com/eclipse/chemclipse/issues/1195)
* Time Range - support user defined labels and initial values [ChemClipse#1193](https://github.com/eclipse/chemclipse/issues/1193)
* Chromatogram Filter - select Retention Index by column [ChemClipse#1192](https://github.com/eclipse/chemclipse/issues/1192)
* Flavor Marker - add manually verified option [ChemClipse#1191](https://github.com/eclipse/chemclipse/issues/1191)
* ILibraryInformation - add index field [ChemClipse#1190](https://github.com/eclipse/chemclipse/issues/1190)
* Box Plot [SWTChart#306](https://github.com/eclipse/swtchart/issues/306)

## 20221118
* Fixed .pkf stream not closing [OpenChrom#318](https://github.com/OpenChrom/openchrom/issues/318)
* Crash on Linux [OpenChrom#317](https://github.com/OpenChrom/openchrom/issues/317)
* Relabeled the PCA perspective [ChemClipse#1189](https://github.com/eclipse/chemclipse/issues/1189)
* Add a Quick Access button [ChemClipse#1188](https://github.com/eclipse/chemclipse/issues/1188)
* Fixed no Windows drives but C:\ being shown in the Data Explorer [ChemClipse#1187](https://github.com/eclipse/chemclipse/issues/1187)
* Changed Toolbar order [ChemClipse#1179](https://github.com/eclipse/chemclipse/issues/1179)
* Harmonize SeparationColumnType and RetentionIndexType [ChemClipse#1176](https://github.com/eclipse/chemclipse/issues/1176)
* Fixed broken segment width and window size settings [ChemClipse#1173](https://github.com/eclipse/chemclipse/issues/1173)
* Use IonRange instead of int array, add accessor [ChemClipse#1170](https://github.com/eclipse/chemclipse/issues/1170)

## 20221028
* Removed separation column enum internal name [ChemClipse#1164](https://github.com/eclipse/chemclipse/issues/1164)

## 20221021
* Template Processor - export field editors [OpenChrom#314](https://github.com/OpenChrom/openchrom/issues/314)
* Process Entry - add an option to skip validation for label display [ChemClipse#1163](https://github.com/eclipse/chemclipse/issues/1163)
* CalibrationMethod - support human friendly names [ChemClipse#1162](https://github.com/eclipse/chemclipse/issues/1162)
* Scan Duplicator - avoid retention time shift [ChemClipse#1161](https://github.com/eclipse/chemclipse/issues/1161)
* PCA Perspective - add feature data matrix export option [ChemClipse#1160](https://github.com/eclipse/chemclipse/issues/1160)
* PCA Perspective - enable feature selection/deselection [ChemClipse#1159](https://github.com/eclipse/chemclipse/issues/1159)
* Improve the processor preference page [ChemClipse#1158](https://github.com/eclipse/chemclipse/issues/1158)
* Report Settings - show placeholder options  [ChemClipse#1157](https://github.com/eclipse/chemclipse/issues/1157)
* Updated Orbit to 2022-09 [ChemClipse#1156](https://github.com/eclipse/chemclipse/issues/1156)
* Added (.zip) containers [ChemClipse#1155](https://github.com/eclipse/chemclipse/issues/1155)
* Buffered Selection - remove label experimental [SWTChart#305](https://github.com/eclipse/swtchart/issues/305)

## 20221007
* Scan Chart - combo box opaque on Linux/GTK  [ChemClipse#1154](https://github.com/eclipse/chemclipse/issues/1154)
* Extend the file export and report placeholder [ChemClipse#1153](https://github.com/eclipse/chemclipse/issues/1153)
* Export the cheat sheets [ChemClipse#1152](https://github.com/eclipse/chemclipse/issues/1152)
* Clipboard - support for image and text data [SWTChart#304](https://github.com/eclipse/swtchart/issues/304)

## 20220930
* Refactor Compensation Quantifier [OpenChrom#307](https://github.com/OpenChrom/openchrom/issues/307)
* Refactor Quant Ratio Classifier [OpenChrom#306](https://github.com/OpenChrom/openchrom/issues/306)
* Compensation Quantifier Editor [OpenChrom#305](https://github.com/OpenChrom/openchrom/issues/305)
* PCA - display the explained variance [ChemClipse#1151](https://github.com/eclipse/chemclipse/issues/1151)
* Added "Cheatsheets" (interactive Tutorials) [ChemClipse#1150](https://github.com/eclipse/chemclipse/issues/1150)
* Sequence Support - match file extension [ChemClipse#1149](https://github.com/eclipse/chemclipse/issues/1149)
* Dynamic Settings Manager - add sort option [ChemClipse#1146](https://github.com/eclipse/chemclipse/issues/1146)
* Time Ranges UI - add select previous/next button [ChemClipse#1142](https://github.com/eclipse/chemclipse/issues/1142)
* Fixed the PCA Files tile label [ChemClipse#1140](https://github.com/eclipse/chemclipse/issues/1140)
* Refactor assets support [ChemClipse#1139](https://github.com/eclipse/chemclipse/issues/1139)
* Renamed Mass Spectrum List [ChemClipse#1138](https://github.com/eclipse/chemclipse/issues/1138)
* PCA - create binary file for data exchange [ChemClipse#1135](https://github.com/eclipse/chemclipse/issues/1135)
* Allow both upper and lower case for MS database file endings [ChemClipse#1134](https://github.com/eclipse/chemclipse/issues/1134)
* PCA - update labels on selection [ChemClipse#1131](https://github.com/eclipse/chemclipse/issues/1131)
* Added more dark mode coloring [ChemClipse#1132](https://github.com/eclipse/chemclipse/issues/1132)
* PCA - enble variable color support [ChemClipse#1128](https://github.com/eclipse/chemclipse/issues/1128)

## 20220913
* Added a table input to the Peak Compensation Quantifier. [OpenChrom#304](https://github.com/OpenChrom/openchrom/pull/304)
* Added color handling, sample / feature selection, auto updates, export, label selection to the PCA Editor. [ChemClipse#1125](https://github.com/eclipse/chemclipse/issues/1125), [SWTChart#302](https://github.com/eclipse/swtchart/issues/302)
* Fixed `.cal` file ending being duplicated [ChemClipse#1124](https://github.com/eclipse/chemclipse/issues/1124)

## 20220902
* Fixed saving and filename display of `.animl` chromatograms. [OpenChrom#285](https://github.com/OpenChrom/openchrom/issues/285)
* Fixed PCA colors not updating when changing settings. [ChemClipse#1113](https://github.com/eclipse/chemclipse/issues/1113)
* Fixed `.cal` file selection not working with upper/lower case in the Calibration Editor [ChemClipse#1123](https://github.com/eclipse/chemclipse/issues/1123)
* Fixed Windows and macOS icons at higher resolutions. [OpenChrom#299](https://github.com/OpenChrom/openchrom/pull/299)
* Fixed file converters getting chosen for directories. [ChemClipse#1112](https://github.com/eclipse/chemclipse/pull/1112)
* Fixed performance for Mass Spectra handling slightly. [ChemClipse#1109](https://github.com/eclipse/chemclipse/pull/1109)
* Added settings table for Standards Referencer and Assigner. [OpenChrom#300](https://github.com/OpenChrom/openchrom/pull/300)
* Added labels to the Template combo boxes [OpenChrom#298](https://github.com/OpenChrom/openchrom/pull/298)
* Added header option and additional fields to the Quantitation Report. [ChemClipse#1114](https://github.com/eclipse/chemclipse/issues/1114)
* Added a Retention Index Calculator based on saved settings instead of files. [ChemClipse#1121](https://github.com/eclipse/chemclipse/issues/1121)
* Added a German translation of the main menu. [ChemClipse#1122](https://github.com/eclipse/chemclipse/pull/1122)
* Added an UI optimized for dark mode. [ChemClipse#1118](https://github.com/eclipse/chemclipse/pull/1118), [SWTChart#300](https://github.com/eclipse/swtchart/pull/300)

## 20220819
* Added a build optimized for Apple M1.
* Added icons to CSV report and template processors. [OpenChrom#296](https://github.com/OpenChrom/openchrom/pull/296)
* Added a tabular input to the template integrator. [OpenChrom#295](https://github.com/OpenChrom/openchrom/pull/295)
* Added support for `.btmsp` databases consisting of multiple main spectra projections. [OpenChrom#294](https://github.com/OpenChrom/openchrom/pull/294)
* Added a reference identifier column to the Peak Quantitation list. [ChemClipse#1111](https://github.com/eclipse/chemclipse/issues/1111)
* Added a delete quantitation references Peak Filter [ChemClipse#1110](https://github.com/eclipse/chemclipse/issues/1110)
* Added a title based on user input in the PCA editor [ChemClipse#1107](https://github.com/eclipse/chemclipse/issues/1107)
* Added a Scan Duplicator filter to artificially increase the scan density [ChemClipse#1104](https://github.com/eclipse/chemclipse/issues/1104)
* Fixed signal value in Scan Chart and Scan Table maxing out at a fixed value [ChemClipse#1100](https://github.com/eclipse/chemclipse/issues/1100)
* Fixed diagram reset always selecting the first peak [ChemClipse#1106](https://github.com/eclipse/chemclipse/pull/1106)
* Fixed hidden editor toolbars not updating with more than one chromatogram [ChemClipse#1105](https://github.com/eclipse/chemclipse/pull/1105)

## 20220805
* Fixed `.animl` saving and filename display. [OpenChrom#286](https://github.com/OpenChrom/openchrom/pull/286)
* Added icons to the right-click menu. [OpenChrom#287](https://github.com/OpenChrom/openchrom/pull/287). [ChemClipse#1097](https://github.com/eclipse/chemclipse/pull/1097), [ChemClipse#1093](https://github.com/eclipse/chemclipse/pull/1093), [SWTChart#299](https://github.com/eclipse/swtchart/pull/299), [SWTChart#296](https://github.com/eclipse/swtchart/pull/296)
* Added context-sensitive help. [ChemClipse#1099](https://github.com/eclipse/chemclipse/pull/1099)
* Added a right-click menu to the PCR chart. [ChemClipse#1094](https://github.com/eclipse/chemclipse/pull/1094)
* Added `*.cal` export for GC-FID. [ChemClipse#1092](https://github.com/eclipse/chemclipse/issues/1092)
* Added process methods to the <kbd>CTRL</kbd> + <kbd>3</kbd> command menu. [ChemClipse#1089](https://github.com/eclipse/chemclipse/pull/1089)
* Added undo/redo to all filters that delete peaks. [ChemClipse#1087](https://github.com/eclipse/chemclipse/pull/1087)
* Added partial German translations. [SWTChart#298](https://github.com/eclipse/swtchart/pull/298)

## 20220714
* Added user configurable `.csv` and `.xlsx` PCR reports. [ChemClipse#1086](https://github.com/eclipse/chemclipse/pull/1086)
* Added a gray scale color scheme to Chromatogram Overlay. [ChemClipse#1082](https://github.com/eclipse/chemclipse/issues/1082)
* Changed the Peak Detector Template file extension to `*.pdt` [OpenChrom#280](https://github.com/OpenChrom/openchrom/issues/280)

## 20220708
* Added an optimal low-resolution MS ion rounding scheme. [ChemClipse#1081](https://github.com/eclipse/chemclipse/issues/1081)
* Added undo/redo to Savitzky-Golay smoothing on MSD chromatograms [ChemClipse#1079](https://github.com/eclipse/chemclipse/issues/1079)
* Added an option to the Peak Integrator to disallow negative areas. [ChemClipse#1078](https://github.com/eclipse/chemclipse/issues/1078)
* Fixed combo box background being transparent on Ubuntu's default Yaru theme. [ChemClipse#1080](https://github.com/eclipse/chemclipse/issues/1080)

## 20220701
* Added options to enable a fixed range for the axis in Scan Chart. [ChemClipse#1076](https://github.com/eclipse/chemclipse/issues/1076)
* Added an option to sort the trace export from Scan Chart.[ChemClipse#1075](https://github.com/eclipse/chemclipse/issues/1075)
* Fixed combo box background being transparent on Ubuntu's default Yaru theme. [ChemClipse#1063](https://github.com/eclipse/chemclipse/issues/1063), [ChemClipse#1070](https://github.com/eclipse/chemclipse/issues/1070)
* Added Peak Filter - Activate/Deactivate by Classification [ChemClipse#1069](https://github.com/eclipse/chemclipse/issues/1069),  [ChemClipse#1067](https://github.com/eclipse/chemclipse/issues/1067)
* Added default `.msl` file extension for Combined Scan Export [ChemClipse#1066](https://github.com/eclipse/chemclipse/issues/1066)
* Added support for CAS and Reference ID in Peak Classifier (Assign) [ChemClipse#1065](https://github.com/eclipse/chemclipse/issues/1065)
* Fixed Peak Classifier (Assign) failing when case-sensitive is deselected [ChemClipse#1064](https://github.com/eclipse/chemclipse/issues/1064)
* Fixed special chars like `;` or `|` breaking the Template Processor. [OpenChrom#277](https://github.com/OpenChrom/openchrom/issues/277)

## 20220614
* Added a filter to delete peaks by a given quantitation limit. [ChemClipse#1062](https://github.com/eclipse/chemclipse/issues/1062)
* Added support for classifying mass spectra from databases. [ChemClipse#1061](https://github.com/eclipse/chemclipse/issues/1061)
* Added a tab to switch in the Targets list. [ChemClipse#1060](https://github.com/eclipse/chemclipse/issues/1060)
* Removed optional plural forms from UI labels. [ChemClipse#1058](https://github.com/eclipse/chemclipse/issues/1058)
* Changed the Named Traces file extension to `*.ntr` [ChemClipse#1057](https://github.com/eclipse/chemclipse/issues/1057)
* Changed the Time Ranges file extension to `*.tra`. [ChemClipse#1056](https://github.com/eclipse/chemclipse/issues/1056)
* Fixed measurement overlays never disappearing. [ChemClipse#1055](https://github.com/eclipse/chemclipse/issues/1055)
* Added functionality to create a combined spectrum from a list of spectra. [ChemClipse#1054](https://github.com/eclipse/chemclipse/issues/1054)
* Changed Peak Identifier Template file extension to `*.pit` [OpenChrom#275](https://github.com/OpenChrom/openchrom/issues/275)
* Added quantitation for the selected peak to Peak Review UI. [OpenChrom#274](https://github.com/OpenChrom/openchrom/issues/274)
* Added manual targets to the Template Review UI. [OpenChrom#273](https://github.com/OpenChrom/openchrom/issues/273)
* Changed the Peak Review Template file extension to `*.prt`. [OpenChrom#272](https://github.com/OpenChrom/openchrom/issues/272)
* Changed the Time Ratio Classifier file extension to `*.tir`. [OpenChrom#271](https://github.com/OpenChrom/openchrom/issues/271)
* Added support for Time Ratio Classifier via process methods. [OpenChrom#271](https://github.com/OpenChrom/openchrom/issues/271)
* Added a compiler for peaks and scans in the Time Ratio Classifier. [OpenChrom#271](https://github.com/OpenChrom/openchrom/issues/271)
* Changed the Trace Ratio Classifier file extension to `*.trr`. [OpenChrom#270](https://github.com/OpenChrom/openchrom/issues/270)
* Added support for Trace Ratio Classifier via process methods. [OpenChrom#270](https://github.com/OpenChrom/openchrom/issues/270)
* Added a compiler for peaks and scans in the Trace Ratio Classifier. [OpenChrom#270](https://github.com/OpenChrom/openchrom/issues/270)
* Changed Named Traces file extension to `*.ntr` [OpenChrom#270](https://github.com/OpenChrom/openchrom/issues/269)
* Changed Time Ranges file extension to `*.tra` [OpenChrom#270](https://github.com/OpenChrom/openchrom/issues/268)

## 20220527
* Fixed selected / combined scan buttons being enabled when no chromatogram is loaded. [ChemClipse#1052](https://github.com/eclipse/chemclipse/issues/1052)
* Added an option to identify a chromatogram against a Library File (MS) entry. [ChemClipse#1053](https://github.com/eclipse/chemclipse/issues/1053)
* Added possibility to create a Combined Scan from chromatogram selection and peaks instead of scans. [ChemClipse#1051](https://github.com/eclipse/chemclipse/issues/1051)
* Added an `*.msl` export converter for the Combined Scan part. [ChemClipse#1050](https://github.com/eclipse/chemclipse/issues/1050)
* Added a system setting for MSD model preferences. [ChemClipse#1049](https://github.com/eclipse/chemclipse/issues/1049)
* Fixed input popup appearing when no chromatogram is set in Time Ranges Chart. [ChemClipse#1043](https://github.com/eclipse/chemclipse/issues/1043)
* Fixed PCR editor save as crashing on @KDE. [ChemClipse#1040](https://github.com/eclipse/chemclipse/issues/1040)
* Fixed zero values being ignored in the HPLC-DAD ARW converter. [ChemClipse#1037](https://github.com/eclipse/chemclipse/issues/1037)

## 20220517
* CSV Report
  * Disable the editor when system settings are chosen. [OpenChrom#256](https://github.com/OpenChrom/openchrom/pull/256)
  * Label the columns to differentiate. [OpenChrom#256](https://github.com/OpenChrom/openchrom/pull/256)
  * Fixed fields getting skipped when no content is available. [OpenChrom#264](https://github.com/OpenChrom/openchrom/pull/264)
  * Added peak width fields. [OpenChrom#264](https://github.com/OpenChrom/openchrom/pull/264)
  * Avoid brackets to create compatible `.csv` [OpenChrom#264](https://github.com/OpenChrom/openchrom/pull/264)
* Added Retention Index to Template Processors [OpenChrom#253](https://github.com/OpenChrom/openchrom/issues/253), [OpenChrom#254](https://github.com/OpenChrom/openchrom/issues/254)
* Added position adjustments on current selection [OpenChrom#255](https://github.com/OpenChrom/openchrom/issues/255)
* Added a chromatogram filter to calculate the RI using information from scans. [OpenChrom#258](https://github.com/OpenChrom/openchrom/issues/258) [ChemClipse#1033](https://github.com/eclipse/chemclipse/issues/1033)
* Added an option to define the match quality for transferred peaks. [OpenChrom#260](https://github.com/OpenChrom/openchrom/issues/260) 
* Added tab, comma, semicolon and whitespace delimiter options to `.xy` [ChemClipse#1035](https://github.com/eclipse/chemclipse/issues/1035)
* Added a limit match factor and quality to the SGH-C Classifier. [ChemClipse#1032](https://github.com/eclipse/chemclipse/issues/1032)
* Added integration based on HPLC-DAD wavelengths. [ChemClipse#1028](https://github.com/eclipse/chemclipse/issues/1028)
* Fixed file saving problems on Linux [ChemClipse#1027](https://github.com/eclipse/chemclipse/pull/1027)
* Fixed molecule resize and scaling. [ChemClipse#1034](https://github.com/eclipse/chemclipse/issues/1034)

## 20220506
* Added Traces Export Option: Named Traces. [ChemClipse#1003](https://github.com/eclipse/chemclipse/issues/1003)
* Added quantitations to `.ocb` exports. [ChemClipse#1005](https://github.com/eclipse/chemclipse/issues/1005)
* Added baseline models to `.ocb` exports. [ChemClipse#1006](https://github.com/eclipse/chemclipse/issues/1006)
* Added a setting to mark peaks with hidden targets [ChemClipse#1008](https://github.com/eclipse/chemclipse/issues/1008)
* Fixed `.mzXML` with namespaces not being read. [ChemClipse#1009](https://github.com/eclipse/chemclipse/pull/1009)
* Fixed asking to save chromatograms twice on exit. [ChemClipse#1019](https://github.com/eclipse/chemclipse/pull/1019)
* Fixed AMDIS setting being initialized with invalid paths. [ChemClipse#1022](https://github.com/eclipse/chemclipse/pull/1022)

## 20220408
* Added parser support for `.cdf` peaks [OpenChrom#237](https://github.com/OpenChrom/openchrom/pull/237)
* Added `.gaml` peaks without baseline as identified scans. [OpenChrom#242](https://github.com/OpenChrom/openchrom/pull/242)
* Added a streamlined PCR perspective. [ChemClipse#984](https://github.com/eclipse/chemclipse/pull/984)
* Fixed Peak/Scan List scrolling to top upon multi selection [ChemClipse#987](https://github.com/eclipse/chemclipse/pull/987)
* Fixed Time Range Selection modifying time ranges out of selection. [ChemClipse#988](https://github.com/eclipse/chemclipse/issues/988)
* Fixed PCA demo data export and processing [ChemClipse#992](https://github.com/eclipse/chemclipse/issues/992)
* Fixed Console not being displayed in Data Analysis. [ChemClipse#993](https://github.com/eclipse/chemclipse/issues/993)
* Added QuantitationEntry support for _n_ signals. [ChemClipse#994](https://github.com/eclipse/chemclipse/issues/994)
* Added setting pages for scan identifiers in the Scan Chart. [ChemClipse#998](https://github.com/eclipse/chemclipse/issues/998)
* Added read only cell access to selected values. [ChemClipse#1000](https://github.com/eclipse/chemclipse/pull/1000)
* Added peak based PCA by retention index. [ChemClipse#1001](https://github.com/eclipse/chemclipse/pull/1001)

## 20220325
* Fixed a crash when `.gaml` files contain peak data but no baseline. [OpenChrom#228](https://github.com/OpenChrom/openchrom/pull/228)
* Fixed peak table lagging when scrolling with arrow keys :arrow_down: [ChemClipse#973](https://github.com/eclipse/chemclipse/pull/973)
* Fixed perspective switcher, asking for a change when switching to current perspective. [ChemClipse#970](https://github.com/eclipse/chemclipse/issues/970)
* Fixed multi selection in Peak/Scan List. [ChemClipse#968](https://github.com/eclipse/chemclipse/pull/968)
* Fixed wizards force closing when double-clicking a file. [ChemClipse#967](https://github.com/eclipse/chemclipse/pull/967)
* Fixed a crash in Scan Comparison. [ChemClipse#955](https://github.com/eclipse/chemclipse/pull/955)
* Fixed a crash in the Scan Table. [ChemClipse#940](https://github.com/eclipse/chemclipse/pull/940)
* Fixed a crash when system settings are saved in the batch process. [ChemClipse#933](https://github.com/eclipse/chemclipse/pull/933)
* Fixed Peak/Scan List not updating when setting new Target Scan by quick access button in Scan Chart. [ChemClipse#935](https://github.com/eclipse/chemclipse/pull/935)
* Fixed welcome screen never disappearing on current macOS. [SWTChart#254](https://github.com/eclipse/swtchart/pull/254) [OpenChrom#128](https://github.com/OpenChrom/openchrom/pull/128) [ChemClipse#688](https://github.com/eclipse/chemclipse/pull/688) [OpenChromThirdparty #13](https://github.com/OpenChrom/openchrom3rdpl/pull/13) [ChemClipse#962](https://github.com/eclipse/chemclipse/pull/962) [ChemClipse#944](https://github.com/eclipse/chemclipse/pull/944) [ChemClipse#941](https://github.com/eclipse/chemclipse/pull/941)
* Added dark mode high DPI compatible icons. [OpenChrom#234](https://github.com/OpenChrom/openchrom/pull/234) [ChemClipse#959](https://github.com/eclipse/chemclipse/pull/959) [ChemClipse#951](https://github.com/eclipse/chemclipse/pull/951) [ChemClipse#946](https://github.com/eclipse/chemclipse/pull/946)
* Added a check for missing traces in Peak Review Direct. [OpenChrom#221](https://github.com/OpenChrom/openchrom/pull/221)
* Added a new red :red_square: color scheme for task tiles. [ChemClipse#971](https://github.com/eclipse/chemclipse/pull/971) [ChemClipse#726](https://github.com/eclipse/chemclipse/pull/726)
* Added bigger fonts on macOS [ChemClipse#958](https://github.com/eclipse/chemclipse/pull/958)

# 1.4.0
## 202203041443
* Added support for the [mMass](https://github.com/xxao/mMass) `.msd` MALDI file format. [ChemClipse#911](https://github.com/eclipse/chemclipse/pull/911)
* Added a filter to enable setting the selected scan via a process method. [ChemClipse#915](https://github.com/eclipse/chemclipse/issues/915)
* Added sample metadata for MALDI-TOF MS spectra. [ChemClipse#914](https://github.com/eclipse/chemclipse/pull/914)
* Added external quantitation reference entry to area % report. [ChemClipse#922](https://github.com/eclipse/chemclipse/pull/922)
* Added alkane calibration standard matching by CAS or IUPAC name. [ChemClipse#923](https://github.com/eclipse/chemclipse/pull/923)
* Fixed Peak/Scan List not updating after hidden in the background. [ChemClipse#913](https://github.com/eclipse/chemclipse/pull/913), [ChemClipse#920](https://github.com/eclipse/chemclipse/pull/920)
* Fixed Targets not updating after hidden in the background. [ChemClipse#926](https://github.com/eclipse/chemclipse/pull/926), [ChemClipse#930](https://github.com/eclipse/chemclipse/pull/930), [ChemClipse#932](https://github.com/eclipse/chemclipse/pull/932)
* Fixed Scan Table not updating after hidden in the background. [ChemClipse#927](https://github.com/eclipse/chemclipse/pull/927), [ChemClipse#930](https://github.com/eclipse/chemclipse/pull/930)
* Fixed Scan Chart not updating after hidden in the background. [ChemClipse#929](https://github.com/eclipse/chemclipse/pull/929), [ChemClipse#930](https://github.com/eclipse/chemclipse/pull/930)
* Fixed Scan Comparison not updating after hidden in the background. [ChemClipse#931](https://github.com/eclipse/chemclipse/pull/931)
* Fixed undoable :leftwards_arrow_with_hook: filters resetting the chart range. [ChemClipse#917](https://github.com/eclipse/chemclipse/pull/917)
* Fixed Peak Traces not updating after hidden in the background. [ChemClipse#924](https://github.com/eclipse/chemclipse/pull/924)
* Fixed MALDI ion table performance when loading high-resolution data. [ChemClipse#910](https://github.com/eclipse/chemclipse/pull/910)
* Fixed bright yellow :yellow_square: background colors. [ChemClipse#928](https://github.com/eclipse/chemclipse/pull/928)
* Fixed [AnIML](https://github.com/AnIML/) converter reading unrelated files and crashing. [OpenChrom#215](https://github.com/OpenChrom/openchrom/pull/215)

## 202202181446
* Added softer background colors to ratio and peak status texts. [OpenChrom#207](https://github.com/OpenChrom/openchrom/pull/207)
* Added quantification fields to the `.csv` report builder. [OpenChrom#208](https://github.com/OpenChrom/openchrom/pull/208)
* Added undo/redo support for Denoising [ChemClipse#903](https://github.com/eclipse/chemclipse/pull/903)
* Added performance improvements to importing MALDI-TOF MS data. [ChemClipse#904](https://github.com/eclipse/chemclipse/pull/907)
* Added performance improvements when MSD datebases are not available. [ChemClipse#904](https://github.com/eclipse/chemclipse/pull/904)
* Added a delimiter option to the [[CSV]] chromatogram import. [ChemClipse#909](https://github.com/eclipse/chemclipse/issues/909)
* Fixed a compatibility problem in GC-FID `.animl` export. [OpenChrom#209](https://github.com/OpenChrom/openchrom/pull/209)
* Fixed chromatogram not refreshing when changing label settings. [ChemClipse#905](https://github.com/eclipse/chemclipse/pull/905)
* Fixed chromatogram reference dropdown box not updating labels. [ChemClipse#906](https://github.com/eclipse/chemclipse/pull/906)
* Fixed performance problems when `.msl` and `nist.db` identifiers are not configured. [ChemClipse#904](https://github.com/eclipse/chemclipse/pull/904)
* Fixed a resource leak when using Peak Review/Detection wizards. [OpenChrom#211](https://github.com/OpenChrom/openchrom/pull/211)
* Removed the peak filter setting from the Bruker flex plugin.

## 202202110424
* Added Peak Review [Template] and [Direct] modus for HPLC-DAD and UV/Vis [OpenChrom#198](https://github.com/OpenChrom/openchrom/issues/198)
* Added column width/order saving to Peak Review UI [OpenChrom#204](https://github.com/OpenChrom/openchrom/pull/204)
* Added plotting hints to the `animl` exporters. [OpenChrom#206](https://github.com/OpenChrom/openchrom/pull/206)
* Added undo/redo for peak/scan deletion. [ChemClipse#886](https://github.com/eclipse/chemclipse/pull/886)
* Added a user configurable limit for undo actions. [ChemClipse#892](https://github.com/eclipse/chemclipse/pull/892)
* Added a method to enable the rasterization of HPLC-DAD data. [ChemClipse#899](https://github.com/eclipse/chemclipse/pull/892)
* Fixed required fields missing in the `.animl` exporters. [OpenChrom#205](https://github.com/OpenChrom/openchrom/pull/205)
* Fixed an update loop in profile mass spectrum editor. [ChemClipse#881](https://github.com/eclipse/chemclipse/pull/881)
* Fixed chromatogram not getting set dirty when quantifying peaks. [ChemClipse#882](https://github.com/eclipse/chemclipse/pull/882)
* Fixed editor extend Y label mentioning the wrong axis. [ChemClipse#883](https://github.com/eclipse/chemclipse/issues/883)
* Fixed chromatogram chart wizards not inheriting the extend Y option. [ChemClipse#884](https://github.com/eclipse/chemclipse/issues/884)
* Fixed link peak/scan list with editor using the wrong icon. [ChemClipse#890](https://github.com/eclipse/chemclipse/pull/890) [ChemClipse#900](https://github.com/eclipse/chemclipse/pull/900)
* Fixed database editor button not toggling their toolbars. [ChemClipse#891](https://github.com/eclipse/chemclipse/pull/891)
* Fixed retention index to retention time mapping sometimes failing. [ChemClipse#898](https://github.com/eclipse/chemclipse/issues/898)
* Fixed a performance problem with the Molecule view. [ChemClipse#888](https://github.com/eclipse/chemclipse/pull/888)
* Fixed `*.cal` editor not being marked as dirty when changes were made. [ChemClipse#897](https://github.com/eclipse/chemclipse/pull/897)
* Fixed Scan Remover Filter sometimes failing. [ChemClipse#902](https://github.com/eclipse/chemclipse/issues/902)

## 202201211106
* Added a mass spectral hash (splash) converter. [OpenChrom#107](https://github.com/OpenChrom/openchrom/pull/107)
* Added full scans to `.animl` MS chromatograms. [OpenChrom#197](https://github.com/OpenChrom/openchrom/pull/197)
* Added additional fields to the CSV report. [OpenChrom#196](https://github.com/OpenChrom/openchrom/pull/196)
* Added softer background colors to quantitation and targets list. [ChemClipse#870](https://github.com/eclipse/chemclipse/pull/870)
* Fixed chromatogram editor not being marked as changed consistently. [ChemClipse#879](https://github.com/eclipse/chemclipse/pull/879), [ChemClipse#875](https://github.com/eclipse/chemclipse/pull/875), [ChemClipse#873](https://github.com/eclipse/chemclipse/pull/873)
* Fixed database editor not being marked as changed. [ChemClipse#877](https://github.com/eclipse/chemclipse/pull/877)
* Fixed a crash in the quantitation report. [ChemClipse#878](https://github.com/eclipse/chemclipse/issues/878)
* Fixed mass spectrum editor being marked as dirty when there are no changes. [ChemClipse#876](https://github.com/eclipse/chemclipse/pull/876)

## 202201121633
* Peak Detector [Template]
  * Added a button to adjust the start/stop retention time of all listed position markers at once. [OpenChrom#181](https://github.com/OpenChrom/openchrom/issues/181)
  * Removed the necessity to press the "Save" :floppy_disk: button when changing values. [OpenChrom#180](https://github.com/OpenChrom/openchrom/issues/180)
* Added a proper table representation in the settings to the
  * Peak Identifier [Template] [OpenChrom#182](https://github.com/OpenChrom/openchrom/issues/182)
  * Trace Ratio Classifier [OpenChrom#183](https://github.com/OpenChrom/openchrom/issues/183)
  * Time Ratio Classifier [OpenChrom#184](https://github.com/OpenChrom/openchrom/issues/184)
  * Quant Ratio Classifier [OpenChrom#185](https://github.com/OpenChrom/openchrom/issues/185)
* Added a peak "Named Traces" export for import in the chromatogram overlay. [OpenChrom#190](https://github.com/OpenChrom/openchrom/issues/190)
* Added a user configurable `.csv` Report. [OpenChrom#191](https://github.com/OpenChrom/openchrom/pull/191)
* Fixed `.pdf` report
  * for HPLC-DAD chromatograms with negative intensities. [OpenChrom#193](https://github.com/OpenChrom/openchrom/pull/193)
  * printing empty tables when there are no peaks. [OpenChrom#193](https://github.com/OpenChrom/openchrom/pull/193)
* Added optional processor settings to the `.pdf` report header. [OpenChrom#194](https://github.com/OpenChrom/openchrom/pull/194)
* Fixed HPLC-DAD `.ocb` chromatograms not importing peaks. [ChemClipse#858](https://github.com/eclipse/chemclipse/pull/858)
* Added a rename :label: description button to the process method editor. [ChemClipse#861](https://github.com/eclipse/chemclipse/issues/861)
* Added a penalty calculation view to visualize the parameters. [ChemClipse#863](https://github.com/eclipse/chemclipse/issues/863)
* Fixed batch job not being marked with `*` when modifying entries. [ChemClipse#868](https://github.com/eclipse/chemclipse/issues/868)

## 202112230244
* Added Thermo GC-FID (`*.raw`) import converter.
* Fixed `.mzML` standards compliance problems. [ChemClipse#855](https://github.com/eclipse/chemclipse/pull/855)

## 202112170300
* Fixed `.mzML` standards compliance problems. [ChemClipse#852](https://github.com/eclipse/chemclipse/pull/852)
* Fixed separation column resetting. [ChemClipse#851](https://github.com/eclipse/chemclipse/pull/851)
* Fixed `.animl` chromatograms not getting detected. [OpenChrom#177](https://github.com/OpenChrom/openchrom/pull/177)
* Added default icons to the quick access toolbar. [ChemClipse#849](https://github.com/eclipse/chemclipse/pull/849)
* Added icons to the toolbar visibility switches. [ChemClipse#847](https://github.com/eclipse/chemclipse/pull/847)
* Added a date hint for the Shimadzu `*.qgd` files as access time.

## 202112100257
* Fixed `.mzML` standards compliance problems. [ChemClipse#844](https://github.com/eclipse/chemclipse/pull/844), [ChemClipse#845](https://github.com/eclipse/chemclipse/pull/845)
* Fixed `File` → `Import` → `Chromatogram Import` [ChemClipse#841](https://github.com/eclipse/chemclipse/issues/841)
* Fixed quantitation results showing a concentration of 0 when no measurement was done. [ChemClipse#840](https://github.com/eclipse/chemclipse/issues/840)
* Fixed Chromtech (`*.dat`) files showing the wrong month.
* Added the CAS number to the peak quantitation list [ChemClipse#840](https://github.com/eclipse/chemclipse/issues/840)
* Added support for `.dx` FT-IR data. [ChemClipse#843](https://github.com/eclipse/chemclipse/pull/843)
* Added an option to not sort the extracted traces. [ChemClipse#839](https://github.com/eclipse/chemclipse/issues/839)
* Added a proprietary vendor file batch convert dialog.

## 202112031323
* Fixed retention index being exported twice in the CSV mass spectrum identification list. [ChemClipse#836](https://github.com/eclipse/chemclipse/issues/836)
* Fixed :red_circle: decorations failing for the search case-sensitive button. [ChemClipse#832](https://github.com/eclipse/chemclipse/issues/832)
* Fixed special chars like `[` or `)` which can be found in complex IUPAC names, disturbing the peak list search. [ChemClipse#831](https://github.com/eclipse/chemclipse/issues/831)
* Fixed cryptic string validation messages being presented to the end user. [ChemClipse#828](https://github.com/eclipse/chemclipse/pull/828)
* Fixed the peak scan list not updating on macOS when integrating. [ChemClipse#822](https://github.com/eclipse/chemclipse/issues/822)
* Fixed FT-IR transmission spectra showing odd values when no absorption was measured. [ChemClipse#821](https://github.com/eclipse/chemclipse/pull/821)
* Fixed peak detector UI methods freezing when the ion was not found in the chromatogram. [OpenChrom#174](https://github.com/OpenChrom/openchrom/issues/174)
* Fixed NMR digital filter removal and phase correction. [OpenChrom#171](https://github.com/OpenChrom/openchrom/pull/171)
* Fixed Roche LightCycler showing duplicated color compensated data in some cases.
* Fixed Thermo Nicolet `*.spc`, `*.spa` FT-IR converter failing to detect and open data and import original measurement date.
* Fixed importing the Thermo Atlas files in edge cases.
* Added support for MassHunter QTOF data.
* Added a message when a parameter requires not to be left empty. [ChemClipse#835](https://github.com/eclipse/chemclipse/pull/835)
* Added a tabular log viewer with color coded lines for :warning: warnings and :exclamation: errors, as well as :information_source: status lines and :heavy_check_mark: success messages. [ChemClipse#827](https://github.com/eclipse/chemclipse/pull/827)
* Added a position marker :small_red_triangle: in the chromatogram editor retention time axis. [ChemClipse#825](https://github.com/eclipse/chemclipse/issues/825) [SWTChart#278](https://github.com/eclipse/swtchart/issues/278)
* Added an option to make axis lines optional. [SWTChart#274](https://github.com/eclipse/swtchart/issues/274)

## 202111240944
* Added a switch between transmission and absorbance in FT-IR. [OpenChrom#164](https://github.com/OpenChrom/openchrom/pull/164) [ChemClipse#811](https://github.com/eclipse/chemclipse/issue/811)
* Added support to filter per wavelength in HPLC-DAD 1st derivative peak detection. [ChemClipse#801](https://github.com/eclipse/chemclipse/pull/801)
* Added a help text to the molecule view when no target is selected. [ChemClipse#806](https://github.com/eclipse/chemclipse/pull/806)
* Added a new icon for targets, scan table and peak details. [ChemClipse#815](https://github.com/eclipse/chemclipse/pull/815)
* Added a system setting to skip validation for edge cases. [ChemClipse#819](https://github.com/eclipse/chemclipse/issues/819)
* Added an option to make axis lines optional. [SWTChart#274](https://github.com/eclipse/swtchart/issues/274)
* Added support for Thermo Galactic Grams `.spc` FT-IR transmission spectra.
* Fixed legends for inverted axes. [SWTChart#276](https://github.com/eclipse/swtchart/pull/276)
* Fixed separation column handling. [ChemClipse#816](https://github.com/eclipse/chemclipse/issues/816)
* Fixed the Y axis for FT-IR. [ChemClipse#812](https://github.com/eclipse/chemclipse/pull/812)
* Fixed scans and peaks overlapping in the Peak Scan List. [ChemClipse#817](https://github.com/eclipse/chemclipse/pull/817)/[ChemClipse#818](https://github.com/eclipse/chemclipse/pull/818)
* Fixed the custom size chart exports being blank. [SWTChart#273](https://github.com/eclipse/swtchart/pull/273)

## 202111111517
* Fixed retention index map (from `.cal`) could not be found. [ChemClipse#804](https://github.com/eclipse/chemclipse/pull/804)
* Added an SRI instruments PeakSimple GC-FID converter.
* Added an option to filter low intensity scans for Thermo `.raw` files.

## 202110290910

* Fixed peak review crashing when the boundary is too wide. [OpenChrom#143](https://github.com/OpenChrom/openchrom/issues/143)
* Added a new `Dynamic Offset` option to the peak review UI. [OpenChrom#144](https://github.com/OpenChrom/openchrom/issues/144)
* Added new hotkey keypad <kbd>+</kbd> and <kbd>-</kbd> to zoom in/out with configurable offset in the settings page to the peak review UI. [OpenChrom#160](https://github.com/OpenChrom/openchrom/issues/160) [OpenChrom#161](https://github.com/OpenChrom/openchrom/pull/161)
* Added read/write support for `.animl` :tiger: mass spectra. [https://github.com/OpenChrom/openchrom/pull/158](OpenChrom#158)
* Added title case to the threshold combobox labels. [ChemClipse#793](https://github.com/eclipse/chemclipse/issues/793)
* Fixed peak traces part not unloading when closing a chromatogram editor. [ChemClipse#794](https://github.com/eclipse/chemclipse/issues/794)
* Fixed peak traces not being disabled when GC-FID data is loaded. [ChemClipse#794](https://github.com/eclipse/chemclipse/issues/794)
* Added support for delete visible/hidden series menu entries when loading HPLC-DAD files. [ChemClipse#794](https://github.com/eclipse/chemclipse/issues/794)
* Fixed peak traces view not updating when the peak has been modified. [ChemClipse#794](https://github.com/eclipse/chemclipse/issues/794)
* Fixed Thermo Atlas GC-FID import when runs were stopped manually.
* Added copy traces (wavelengths) to the scan chart view. [ChemClipse#795](https://github.com/eclipse/chemclipse/issues/795)
* Added copy traces (wavelengths) to the scan table view. [ChemClipse#796](https://github.com/eclipse/chemclipse/issues/796)
* Added support for `MM` (manual, manual) HPLC-DAD peak detection. [ChemClipse#797](https://github.com/eclipse/chemclipse/issues/797)
* Fixed area % filter failing to load settings and clarified labels. [ChemClipse#802](https://github.com/eclipse/chemclipse/issues/802)
* Fixed borders when exporting bitmaps on Windows. [SWTChart#271](https://github.com/eclipse/swtchart/issues/271)
* Added a chart menu entry to set a specific X/Y range. [SWTChart#272](https://github.com/eclipse/swtchart/issues/272)

## 202110220816

* Added grouping by start and stop retention in the peak template report. [OpenChrom#159](https://github.com/OpenChrom/openchrom/issues/159)
* Fixed PCR plate chart conflicting when opening multiple files. [ChemClipse#766](https://github.com/eclipse/chemclipse/issues/766)
* Added a button to toggle zoom for the heatmap when looking at HPLC-DAD data. [ChemClipse#768](https://github.com/eclipse/chemclipse/issues/768)
* Added a missing settings page for the first derivative peak detector when applying it to HPLC-DAD data. [ChemClipse#770](https://github.com/eclipse/chemclipse/issues/770)
* Added `Save As...` to the process method editor. [ChemClipse#773](https://github.com/eclipse/chemclipse/issues/773)
* Fixed ZeroSet not working for HPLC-DAD `*.ocb` files. [ChemClipse#775](https://github.com/eclipse/chemclipse/issues/775)
* Added support for charset selection when importing `*.msl`, `*.msp` files. [ChemClipse#789](https://github.com/eclipse/chemclipse/issues/789)
* Fixed chromatogram overlay mirror setting the wrong item in the combobox if the description was the same for all listed chromatograms.[ChemClipse#790](https://github.com/eclipse/chemclipse/issues/790)
* Fixed method editor not being marked as changed when editing header fields [ChemClipse#791](https://github.com/eclipse/chemclipse/issues/791)
* Fixed Thermo Atlas FID intensities.
* Fixed Thermo Atlas file names.
* Added an option to the Bitmap export for specific sizes. [SWTChart#271](https://github.com/eclipse/swtchart/issues/271)
* Added a chart menu entry to set a specific X/Y range. [SWTChart#272](https://github.com/eclipse/swtchart/issues/272)
* Fixed antlr/TokenStream error when parsing directories for JCAMP-DX NMR files.

## 202110110510

* Added standard assignment by traces to aid setting deuterated standards. [OpenChrom#154](https://github.com/OpenChrom/openchrom/issues/154)
* Added labels to the ion rounding system setting. [ChemClipse#760](https://github.com/eclipse/chemclipse/issues/760)
* Added the number of files to the batch process editor [ChemClipse#763](https://github.com/eclipse/chemclipse/pull/763)
* Removed `ALL CAPS` settings from the 1st derivative peak detection settings dialog. [ChemClipse#756](https://github.com/eclipse/chemclipse/pull/756)
* Fixed existing files not being listed in the process method `Save As...` dialog. [ChemClipse#773](https://github.com/eclipse/chemclipse/issues/773)

## 202110040843

* Replaced window combo boxes with validated integer. [ChemClipse#737](https://github.com/eclipse/chemclipse/pull/737)
* Replaced segment width combo boxes with integer fields. ​[ChemClipse#753](https://github.com/eclipse/chemclipse/pull/753)
* Fixed methods being marked as modified* by default. [ChemClipse#747](https://github.com/eclipse/chemclipse/pull/747)
* Fixed PCA perspective freezing when it is started on first run. [ChemClipse#749](https://github.com/eclipse/chemclipse/issues/749)
* Fixed referenced chromatogram mapping to the master in the Chromatogram Overlay. [ChemClipse#752](https://github.com/eclipse/chemclipse/pull/752)
* Added `Save As...` to the process method editor. [ChemClipse#758](https://github.com/eclipse/chemclipse/pull/758)
* Added labels to the Ion Round process setting. [ChemClipse#760](https://github.com/eclipse/chemclipse/issues/760)
* Added support for MSD chromatograms in `.animl` :tiger: format. [OpenChrom#140](https://github.com/OpenChrom/openchrom/pull/140)
* Added support for Thermo Atlas GC-FID files.
* Removed ALL CAPS settings from the 1st derivative peak detection settings dialog. [ChemClipse#756](https://github.com/eclipse/chemclipse/pull/756)

## 202109161221
* Added read/write support for `.animl` :tiger: FID chromatograms. [OpenChrom#134](https://github.com/OpenChrom/openchrom/pull/134)
* Added a tabular UI for the Template Report [OpenChrom#137](https://github.com/OpenChrom/openchrom/issues/137)/[ChemClipse#735](https://github.com/eclipse/chemclipse/issues/735)
* Added column selection to the :clipboard: Template Report [OpenChrom#139](https://github.com/OpenChrom/openchrom/issues/139)
* Fixed chromatograms not being marked as dirty after changes to it. [ChemClipse#730](https://github.com/eclipse/chemclipse/pull/730)
* Fixed chart label descriptions not updating when data was mapped. [ChemClipse#732](https://github.com/eclipse/chemclipse/pull/732)/[SWTChart#266](https://github.com/eclipse/swtchart/pull/266)
* Fixed total intensity chromatogram for DAD data. [ChemClipse#719](https://github.com/eclipse/chemclipse/pull/719)
* Fixed Waters file name and index not getting displayed
* Added automatic zoom :mag_right:  out when changing back to TIC. [ChemClipse#719](https://github.com/eclipse/chemclipse/pull/719)
* Added automatic zoom reset after zero setting. [ChemClipse#719](https://github.com/eclipse/chemclipse/pull/719)
* Added a sort :abc: button to the batch process. [ChemClipse#738](https://github.com/eclipse/chemclipse/issues/738)/[ChemClipse#739](https://github.com/eclipse/chemclipse/issues/739)
* Added a `Delete All` :x: button to the process method. [ChemClipse#740](https://github.com/eclipse/chemclipse/issues/740)
* Added a dialog to import multiple reference chromatograms at once. [ChemClipse#741](https://github.com/eclipse/chemclipse/issues/741)
* Added an option to rename the chromatogram header when switching to a reference [ChemClipse#742](https://github.com/eclipse/chemclipse/issues/742)
* Added an icon to the chart legend change visibility button. [SWTChart#267](https://github.com/eclipse/swtchart/pull/267)
* Added the possibility to select single Waters _func00x files.

## 202108271134
* Fixed performance problems with extracted wavelength chromatograms (XWC). [ChemClipse#694](https://github.com/eclipse/chemclipse/issues/694)
* Fixed an error that delayed application startup. [ChemClipse#696](https://github.com/eclipse/chemclipse/pull/696)
* Enabled tooltips by default in the PCR chart. [ChemClipse#698](https://github.com/eclipse/chemclipse/pull/698)
* Moved all views but the charts from the PCR perspective into the background. [ChemClipse#698](https://github.com/eclipse/chemclipse/pull/698)
* Fixed `Command` modifier not working on macOS. [ChemClipse#709](https://github.com/eclipse/chemclipse/issues/709) [SWTChart#258](https://github.com/eclipse/swtchart/issues/258)
* Fixed newly opened files being marked as changed. [ChemClipse#703](https://github.com/eclipse/chemclipse/pull/703)
* Fixed editors spawned from data explorer not getting focus. [ChemClipse#703](https://github.com/eclipse/chemclipse/pull/703)
* Added a Max (Spectrum) Plot Chromatogram for HPLC-DAD data. [ChemClipse#706](https://github.com/eclipse/chemclipse/pull/706)
* Fixed HPLC-DAD `.ocb` files not opening. [ChemClipse#708](https://github.com/eclipse/chemclipse/pull/708)
* Added an option to save the default status of method and references toolbar elements. [ChemClipse#710](https://github.com/eclipse/chemclipse/issues/710)
* Improved performance of the chromatogram heatmap. [ChemClipse#712](https://github.com/eclipse/chemclipse/pull/712)
* Added a perspective for HPLC-DAD where the wavelength is selected from a heatmap. [ChemClipse#712](https://github.com/eclipse/chemclipse/pull/712)
* Fixed dropdown box in the showing irrelevant chromatogram overlay types. [ChemClipse#713](https://github.com/eclipse/chemclipse/pull/713)/[ChemClipse#714](https://github.com/eclipse/chemclipse/pull/714)
* Added support for compound information file (`*.CID`) supplied by NIST databases. [ChemClipse#715](https://github.com/eclipse/chemclipse/issues/715)
* Added support for reading chemical structure information from `*.MOL` files as supplied by NIST AMDIS. [ChemClipse#716](https://github.com/eclipse/chemclipse/issues/716)
* Added a `Cancel` button into the process method resume wizard. [ChemClipse#717](https://github.com/eclipse/chemclipse/issues/717)
* Fixed mass spectrum remaining in the comparison scan window after the editor was closed. [ChemClipse#723](https://github.com/eclipse/chemclipse/issues/723)
* Fixed lines marked as invisible in charts, triggering :ghost: tooltips. [SWTChart#256](https://github.com/eclipse/swtchart/pull/256)

## 202108040502
* Added support for `.mzMLb` files [OpenChrom#125](https://github.com/OpenChrom/openchrom/issues/125)
* Improved performance of the Data Explorer when working with larger `.*mz` files [ChemClipse#689](https://github.com/eclipse/chemclipse/issues/689) [OpenChrom#127](https://github.com/OpenChrom/openchrom/pull/127)
* Fixed an application freeze when loading Agilent sequence files.

## 202107151111
* Added support for setting peak detection settings in process methods. [OpenChrom#124](https://github.com/OpenChrom/openchrom/pull/124)
* Added support for setting the review export in process methods. [OpenChrom#123](https://github.com/OpenChrom/openchrom/pull/123)
* Added an option to enable/disable to export the optimized range when exporting peak review files. [OpenChrom#122](https://github.com/OpenChrom/openchrom/pull/122)
* Fixed the dot in `.txt` missing when exporting trace or time ratios. [OpenChrom#121](https://github.com/OpenChrom/openchrom/pull/121)
* Added support for multidimensional data in `CDF` format [OpenChrom#119](https://github.com/OpenChrom/openchrom/issues/119)
* Added support for setting the ion round method and retention index QC in process methods. [ChemClipse#684](https://github.com/eclipse/chemclipse/issues/684)
* Added a peak filter to add a classification to peaks and to skip peaks that contain at least one classification already [ChemClipse#683](https://github.com/eclipse/chemclipse/issues/683)
* Added a filter to remove peak classifiers. [ChemClipse#682](https://github.com/eclipse/chemclipse/issues/682)
* Added an option to choose from regular expression or simpler string comparison in the peak classifier. [ChemClipse#681](https://github.com/eclipse/chemclipse/issues/681)
* Added a toolbar button to show/hide grid lines in charts. [ChemClipse#680](https://github.com/eclipse/chemclipse/issues/680)
* Added a filter to split a chromatogram into a SCAN and SIM reference chromatogram [ChemClipse#679](https://github.com/eclipse/chemclipse/issues/679)
* Added per channel chromatogram subtraction for MS and DAD data. [ChemClipse#677](https://github.com/eclipse/chemclipse/issues/677)

## 202107050846
* Added initial support for reading [.nmrML](https://nmrml.org/) fid data. [OpenChrom#118](https://github.com/OpenChrom/openchrom/pull/118)
* Improved detection speed for `.msl` `.msp` `.xlsx` `.jdx` `.jdl` files. [ChemClipse#675](https://github.com/eclipse/chemclipse/pull/675)
* Added per well coloring to the PCR Well Chart. [ChemClipse#673](https://github.com/eclipse/chemclipse/pull/673)
* Added a slider to the `.ocb` compression settings. [ChemClipse#671](https://github.com/eclipse/chemclipse/pull/671)
* Synchronized the channel across view when selecting one in the PCR editor. [ChemClipse#667](https://github.com/eclipse/chemclipse/pull/667)
* Added options on how to label PCR data by coordinate, sample name or both. [ChemClipse#662](https://github.com/eclipse/chemclipse/pull/662)
* Remember the last location when saving PCR plates. [ChemClipse#665](https://github.com/eclipse/chemclipse/pull/665)
* Added inverse heatmap display for multidimensional GC data. [ChemClipse#663](https://github.com/eclipse/chemclipse/issues/663)
* Added a limit of max 10 M data points to the heatmap. [ChemClipse#660](https://github.com/eclipse/chemclipse/issues/660)
* Added automatic distinguishing between chromatograms and mass spectra for `.mzXML` files. [ChemClipse#658](https://github.com/eclipse/chemclipse/pull/658)
* Added an overlay for MALDI-TOF MS spectra. [ChemClipse#657](https://github.com/eclipse/chemclipse/pull/657)
* Added support for GC-IMS data. [ChemClipse#659](https://github.com/eclipse/chemclipse/issues/659)
* Added a converter for G.A.S `*.mea` files.
* Added an option for to enforce DAD data when clicking on Agilent files.
* Fixed lignin ratio calculation when peaks were identified against a database beforehand. [ChemClipse#656](https://github.com/eclipse/chemclipse/pull/656)
* Added write support for `.mzML` chromatograms. [ChemClipse#654](https://github.com/eclipse/chemclipse/pull/654)
* Added performance measurements to the `Data Explorer` into the log files. [ChemClipse#655](https://github.com/eclipse/chemclipse/pull/655)
* Added number validation to the Savitzky-Golay filter width. [ChemClipse#653](https://github.com/eclipse/chemclipse/pull/653)
* Added an `Aa` icon for case-sensitive search. [ChemClipse#646](https://github.com/eclipse/chemclipse/pull/646)
* Fixed synonyms not getting updated when identification targets are set [ChemClipse#651](https://github.com/eclipse/chemclipse/issues/651)
* Fixed a crash when loading compressed `.mzML` files. [ChemClipse#650](https://github.com/eclipse/chemclipse/pull/650)
* Added support for `.mzData` MALDI-TOF MS files. [ChemClipse#648](https://github.com/eclipse/chemclipse/pull/648)
* Added write support for `.mzData` chromatograms. [ChemClipse#642](https://github.com/eclipse/chemclipse/pull/642)
* Added support for exporting `mzXML` chromatogram with optional value compression. [ChemClipse#640](https://github.com/eclipse/chemclipse/pull/640)/[ChemClipse#637](https://github.com/eclipse/chemclipse/pull/637)
* Fixed minimum limit of `1` being disallowed high/low pass peak/ion filter. [ChemClipse#639](https://github.com/eclipse/chemclipse/issues/639)/[ChemClipse#638](https://github.com/eclipse/chemclipse/issues/638)
* Added a button to switch visibility of all chart legend entries at once. [SWTChart#251](https://github.com/eclipse/swtchart/pull/251)
* Added an icon for the sort table button in the chart legend. [SWTChart#248](https://github.com/eclipse/swtchart/issues/248)
* Added support for the `.hsa` file format, which contains HPLC-DAD data.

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

## 2021051
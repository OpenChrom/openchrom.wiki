# 1.5.38
* Added Pfeiffer MS data import converter.
* Fixed login with SSL inspection firewalls.
* Fixed wrong chromatogram icon being displayed in Data Explorer [ChemClipse#2614](https://github.com/eclipse-chemclipse/chemclipse/pull/2614)

# 1.5.37
* Removed automatic Windows Defender exclusion checks as a Windows update broke it. [Platform#3591](https://github.com/eclipse-platform/eclipse.platform.ui/issues/3591) Follow the instructions from the [FAQ](https://github.com/OpenChrom/openchrom/wiki/faq#why-is-the-startup-slow-on-microsoft-windows) instead for extra startup speed.
* Removed the Windows certificate store refresh [OpenChrom#744](https://github.com/OpenChrom/openchrom/pull/744) for compatibility with Windows update [KB5072033](https://support.microsoft.com/en-us/topic/december-9-2025-kb5072033-os-builds-26200-7462-and-26100-7462-0c1a4334-19ba-406d-bb1e-88fcffc87b79) which otherwise halts application at startup.
* Fixed CSV report not sorting peaks by retention time. [OpenChrom#745](https://github.com/OpenChrom/openchrom/pull/745)
* Fixed batch process not displaying profiles from imported process methods. [ChemClipse#2607](https://github.com/eclipse-chemclipse/chemclipse/pull/2607)

# 1.5.36
* Added certificates from both Java and Windows SSL certificate store. [OpenChrom#743](https://github.com/OpenChrom/openchrom/pull/743)
* Added target rating symbols to Peak/Scan list. [ChemClipse#2599](https://github.com/eclipse-chemclipse/chemclipse/pull/2599) [ChemClipse#2601](https://github.com/eclipse-chemclipse/chemclipse/issues/2601)
* Fixed Peak Review UI chromatogram chart not updating on manually verifying targets. [OpenChrom#741](https://github.com/OpenChrom/openchrom/pull/741)
* Fixed plug-ins not showing as :ballot_box_with_check: installed and reinstalling generating errors. [OpenChrom#740](https://github.com/OpenChrom/openchrom/pull/740)
* Fixed buffered selection displaying a black image on Linux with Wayland. [SWTChart#541](https://github.com/eclipse-swtchart/swtchart/pull/541)
* Fixed :question: help button not showing content in MS database search. [ChemClipse#2596](https://github.com/eclipse-chemclipse/chemclipse/pull/2596)

# 1.5.35
* Added an experimental optimize scan range setting in Peak Detector Template. [OpenChrom#739](https://github.com/OpenChrom/openchrom/issues/739)
* Added accidental zoom prevention check also on mouse wheel zoom handling. [SWTChart#911f79b](https://github.com/eclipse-swtchart/swtchart/commit/911f79b9cbc17903fda663a50fb914092caaa034)
* Added optional prefixes when searching MS databases. [ChemClipse#2596](https://github.com/eclipse-chemclipse/chemclipse/pull/2596)
* Added icons to differentiate in Peak/Scan list. [ChemClipse#2593](https://github.com/eclipse-chemclipse/chemclipse/pull/2593)
* Added checkboxes in the toolbar view controls. [ChemClipse#2584](https://github.com/eclipse-chemclipse/chemclipse/pull/2584)
* Added scalable icons for high DPI displays. [ChemClipse#2588](https://github.com/eclipse-chemclipse/chemclipse/pull/2588) [ChemClipse#2587](https://github.com/eclipse-chemclipse/chemclipse/pull/2587) [ChemClipse#2586](https://github.com/eclipse-chemclipse/chemclipse/pull/2586)
* Fixed macro recorder process methods not getting displayed in the toolbar. [ChemClipse#2598](https://github.com/eclipse-chemclipse/chemclipse/pull/2598)
* Fixed PC axis label of score/loading plot. [ChemClipse#2597](https://github.com/eclipse-chemclipse/chemclipse/pull/2597)
* Fixed Targets part not updating on <kbd>CTRL</kbd> + <kbd>U</kbd>/<kbd>Q</kbd> in `Peak/Scan` list. [ChemClipse#2591](https://github.com/eclipse-chemclipse/chemclipse/pull/2591)
* Removed too large layout spacings between parts. [ChemClipse#2594](https://github.com/eclipse-chemclipse/chemclipse/pull/2594)


# 1.5.34
* Fixed an error on first startup. [OpenChrom#733](https://github.com/OpenChrom/openchrom/pull/733)
* Fixed missing stylesheets. [OpenChrom#732](https://github.com/OpenChrom/openchrom/issues/732)
* Fixed mzMLb ion import performance. [OpenChrom#731](https://github.com/OpenChrom/openchrom/pull/731)
* Fixed HPLC-DAD in GAML format not loading. [OpenChrom#735](https://github.com/OpenChrom/openchrom/issues/735)
* Fixed polarity not read from mzML. [ChemClipse#2567](https://github.com/eclipse-chemclipse/chemclipse/pull/2567), [ChemClipse#2569](https://github.com/eclipse-chemclipse/chemclipse/pull/2569)
* Fixed double dots in PCR export format file endings. [ChemClipse#2576](https://github.com/eclipse-chemclipse/chemclipse/pull/2576)
* Fixed Data Explorer stalling the application on slow drives. [ChemClipse#2570](https://github.com/eclipse-chemclipse/chemclipse/pull/2570)
* Added support for high-resolution MS in Combined Scan. [ChemClipse#2566](https://github.com/eclipse-chemclipse/chemclipse/pull/2566)
* Added longer labels for chromatogram header preferences. [ChemClipse#2579](https://github.com/eclipse-chemclipse/chemclipse/issues/2579)
* Added a progress bar to importing ions from scan proxies. [ChemClipse#2568](https://github.com/eclipse-chemclipse/chemclipse/pull/2568)
* Removed the check for Windows network drives to improve performance. [ChemClipse#2571](https://github.com/eclipse-chemclipse/chemclipse/pull/2571)

# 1.5.33
* Added a minor performance improvement regarding application colors. [SWTChart#531](https://github.com/eclipse-swtchart/swtchart/pull/531)
* Added a small performance improvement for Wikidata queries. [ChemClipse#2563](https://github.com/eclipse-chemclipse/chemclipse/pull/2563)
* Added a chromatogram filter that can split by scan polarity. [ChemClipse#2562](https://github.com/eclipse-chemclipse/chemclipse/pull/2562)
* Added support for TIC-only mzXML chromatograms. [ChemClipse#2561](https://github.com/eclipse-chemclipse/chemclipse/pull/2561)
* Added automatic deletion of transferred scans and transfer closest by default. [ChemClipse#2560](https://github.com/eclipse-chemclipse/chemclipse/pull/2560)
* Added a buffer for identified scans that can be reapplied. [ChemClipse#2558](https://github.com/eclipse-chemclipse/chemclipse/issues/2558)
* Fixed slider in scrollable charts not updating while the mouse is moving on Windows. [SWTChart#532](https://github.com/eclipse-swtchart/swtchart/pull/532)
* Fixed jerky lasso zoom and display problems across operating systems. [SWTChart#534](https://github.com/eclipse-swtchart/swtchart/pull/534)
* Fixed a crash with drag and drop in the Targets list on Windows. [ChemClipse#2564](https://github.com/eclipse-chemclipse/chemclipse/pull/2564)
* Fixed a glitch with 🔴 decorators on Windows by replacing them with toggle buttons. [ChemClipse#2556](https://github.com/eclipse-chemclipse/chemclipse/pull/2556)
* Fixed initial state of case-sensitive search toggle and made it case-insensitive by default. [ChemClipse#2551](https://github.com/eclipse-chemclipse/chemclipse/pull/2551)
* Fixed out of range showing the wrong message on preference validation. [ChemClipse#2550](https://github.com/eclipse-chemclipse/chemclipse/pull/2550)

# 1.5.32
* Fixed a crash when deleting identified scans with referenced spectra. [ChemClipse#2553](https://github.com/eclipse-chemclipse/chemclipse/pull/2553)
* Fixed a crash when opening an HPLC-DAD chromatogram without wavelengths. [ChemClipse#2555](https://github.com/eclipse-chemclipse/chemclipse/pull/2555)
* Added a minor performance improvement regarding application colors. [ChemClipse#2549](https://github.com/eclipse-chemclipse/chemclipse/pull/2549)

# 1.5.31
* Fixed a memory leak when transferring peaks from high resolution chromatograms. [OpenChrom#722](https://github.com/OpenChrom/openchrom/issues/722) [ChemClipse#2530](https://github.com/eclipse-chemclipse/chemclipse/issues/2530)
* Fixed layout problems in column and targets list settings. [ChemClipse#2535](https://github.com/eclipse-chemclipse/chemclipse/issues/2535)
* Added support for GC-FID in JCAMP-DX with `(X++(Y..Y))` data tables. [ChemClipse#2541](https://github.com/eclipse-chemclipse/chemclipse/pull/2541)
* Added a new virtual table checkbox for large library information data sets. [ChemClipse#2540](https://github.com/eclipse-chemclipse/chemclipse/issues/2540)
* Added new scalable icons for high-DPI displays. [ChemClipse#2538](https://github.com/eclipse-chemclipse/chemclipse/pull/2538)
* Added support for header information that requires opening the whole chromatogram. [ChemClipse#2531](https://github.com/eclipse-chemclipse/chemclipse/issues/2531)

# 1.5.30
* Enable Chromatogram Baseline option for FID [OpenChrom#719](https://github.com/OpenChrom/openchrom/pull/719)
* Rename variable to PositionRelativePeakName to avoid confusion using it. [OpenChrom#718](https://github.com/OpenChrom/openchrom/pull/718)
* Bump NetCDF Java to version 5.9.1 [OpenChrom#717](https://github.com/OpenChrom/openchrom/pull/717)
* Add dark mode for CDK molecule [OpenChrom#716](https://github.com/OpenChrom/openchrom/pull/716)
* Chromatogram Splitter - add a filter for nominal MS data [ChemClipse#2526](https://github.com/eclipse-chemclipse/chemclipse/pull/2526)
* PCA, Variable Line Plot, fix highlighting when samples deactivated [ChemClipse#2525](https://github.com/eclipse-chemclipse/chemclipse/pull/2525)
* Fix pixelated info icon [ChemClipse#2522](https://github.com/eclipse-chemclipse/chemclipse/pull/2522)
* PCA, sort Variable Line Plot x axis according group or sample name [ChemClipse#2521](https://github.com/eclipse-chemclipse/chemclipse/pull/2521)
* PCA, use alphanumeric comparator that handles multi digit numerics [ChemClipse#2520](https://github.com/eclipse-chemclipse/chemclipse/pull/2520)
* Improve pixelated "search" icon [ChemClipse#2519](https://github.com/eclipse-chemclipse/chemclipse/pull/2519)
* MassSpectrumComparator - add Spectral Entropy algorithm [ChemClipse#2518](https://github.com/eclipse-chemclipse/chemclipse/pull/2518)
* TextFieldEditor - adjust width and height settings [ChemClipse#2517](https://github.com/eclipse-chemclipse/chemclipse/pull/2517)
* Extracted Ion Signal - add vector length normalization [ChemClipse#2516](https://github.com/eclipse-chemclipse/chemclipse/pull/2516)
* PCA, minor usability improvements [ChemClipse#2514](https://github.com/eclipse-chemclipse/chemclipse/pull/2514)
* Update PDFBox to 2.0.35 [ChemClipse#2512](https://github.com/eclipse-chemclipse/chemclipse/pull/2512) [SWTChart#519](https://github.com/eclipse-swtchart/swtchart/pull/519)

# 1.5.29
* Moved scan chart axis theming to `General > Appearance > Colors and Fonts`. [ChemClipse#2510](https://github.com/eclipse-chemclipse/chemclipse/pull/2510)
* Moved target themeing to `Colors and Fonts` and improved dark mode. [ChemClipse#2505](https://github.com/eclipse-chemclipse/chemclipse/pull/2505)
* Removed unrelated views, parts, and preference pages. [ChemClipse#2511](https://github.com/eclipse-chemclipse/chemclipse/pull/2511)
* Removed mass spectrum centroid vs. profile user settings. [ChemClipse#2508](https://github.com/eclipse-chemclipse/chemclipse/pull/2508)
* Fixed process method execution not keeping the current selection. [ChemClipse#2509](https://github.com/eclipse-chemclipse/chemclipse/pull/2509)
* Fixed CSS theming for scrollable charts. [SWTChart#515](https://github.com/eclipse-swtchart/swtchart/pull/515)

# 1.5.28
* Moved chromatogram chart axis theming to `General > Appearance > Colors and Fonts`. [ChemClipse#2504](https://github.com/eclipse-chemclipse/chemclipse/pull/2504)
* Fixed retention indices not getting parsed from JCAMP-DX chromatograms. [ChemClipse#2503](https://github.com/eclipse-chemclipse/chemclipse/issues/2503)
* Fixed Comparison Scan spectra ordering and coloring. [ChemClipse#2502](https://github.com/eclipse-chemclipse/chemclipse/issues/2502)
* Fixed a crash in Chromatogram Chart. [ChemClipse#2500](https://github.com/eclipse-chemclipse/chemclipse/issues/2500)
* Fixed a crash in the PCR perspective. [ChemClipse#2489](https://github.com/eclipse-chemclipse/chemclipse/issues/2489)
* Fixed :ghost: ions appearing in `.mzXML` converted with mzStar. [ChemClipse#2481](https://github.com/eclipse-chemclipse/chemclipse/pull/2481)
* Fixed multiple mass spectra not showing up in overlay. [ChemClipse#2494](https://github.com/eclipse-chemclipse/chemclipse/pull/2494)
* Fixed a crash in the Targets view. [ChemClipse#2488](https://github.com/eclipse-chemclipse/chemclipse/pull/2488)
* Added highlighting selections to variable line plot. [ChemClipse#2496](https://github.com/eclipse-chemclipse/chemclipse/pull/2496) [ChemClipse#2498](https://github.com/eclipse-chemclipse/chemclipse/pull/2498/) [ChemClipse#2499](https://github.com/eclipse-chemclipse/chemclipse/pull/2499/)
* Added user selectable font size and category labels. [ChemClipse#2495](https://github.com/eclipse-chemclipse/chemclipse/pull/2495/) [ChemClipse#2493](https://github.com/eclipse-chemclipse/chemclipse/pull/2493)
* Added a native text editor for findings. [ChemClipse#2490](https://github.com/eclipse-chemclipse/chemclipse/pull/2490) [ChemClipse#2491](https://github.com/eclipse-chemclipse/chemclipse/pull/2491) [ChemClipse#2492](https://github.com/eclipse-chemclipse/chemclipse/pull/2492)
* Added a high-pass ions filter for MALDI-TOF MS. [ChemClipse#2486](https://github.com/eclipse-chemclipse/chemclipse/pull/2486)

# 1.5.27
* Fixed Excel export/reports. [OpenChrom#713](https://github.com/OpenChrom/openchrom/pull/713) [OpenChrom#714](https://github.com/OpenChrom/openchrom/pull/714)
* Fixed Ratio Tables showing deviation with too many digits. [OpenChrom#712](https://github.com/OpenChrom/openchrom/issues/712)
* Fixed sorting in Feature Statistics. [ChemClipse#2478](https://github.com/eclipse-chemclipse/chemclipse/pull/2478)
* Fixed Fold Change plot not updating on highlight or settings change. [ChemClipse#2471](https://github.com/eclipse-chemclipse/chemclipse/pull/2471)
* Fixed Fold Change, Loadings and Scores not unloading. [ChemClipse#2470](https://github.com/eclipse-chemclipse/chemclipse/pull/2470)
* Fixed small random value replacer not being reproducible. [ChemClipse#2469](https://github.com/eclipse-chemclipse/chemclipse/pull/2469)
* Fixed a crash in CSV chromatogram import. [ChemClipse#2465](https://github.com/eclipse-chemclipse/chemclipse/issues/2465)
* Fixed Scan Chart SVG export showing previous ions. [ChemClipse#2462](https://github.com/eclipse-chemclipse/chemclipse/pull/2462)
* Added `Use All Features` to the feature list right-click menu. [ChemClipse#2468](https://github.com/eclipse-chemclipse/chemclipse/pull/2468)
* Added Variable Line plot to the PCA perspective. [ChemClipse#2484](https://github.com/eclipse-chemclipse/chemclipse/pull/2484)
* Added additional retention indices when reading `*.JDX` libraries. [ChemClipse#2483](https://github.com/eclipse-chemclipse/chemclipse/pull/2483)
* Added Feature Statistics highlighting when selecting in other charts/lists. [ChemClipse#2480](https://github.com/eclipse-chemclipse/chemclipse/pull/2480)
* Added a mean/median MALDI-TOF MS normalizer. [ChemClipse#2473](https://github.com/eclipse-chemclipse/chemclipse/pull/2473)
* Added edit history and feedback tab to MALDI-TOF MS perspective. [ChemClipse#2463](https://github.com/eclipse-chemclipse/chemclipse/pull/2463)

# 1.5.26
* Fixed old repositories slowing down plug-in downloads in system installations. [OpenChrom#711](https://github.com/OpenChrom/openchrom/pull/711)
* Fixed PCA filter file not being read in all cases. [ChemClipse#2450](https://github.com/eclipse-chemclipse/chemclipse/pull/2450)
* Fixed MALDI-TOF MS centroid/profile spectra `.mzData` parsing robustness. [ChemClipse#2446](https://github.com/eclipse-chemclipse/chemclipse/pull/2446/)
* Fixed PCA long text file extraction filtering. [ChemClipse#2447](https://github.com/eclipse-chemclipse/chemclipse/pull/2447)
* Fixed a crash when mzData description is missing. [ChemClipse#2441](https://github.com/eclipse-chemclipse/chemclipse/pull/2441)
* Fixed crashes when mMass `.msd` files don't contain all metadata fields. [ChemClipse#2438](https://github.com/eclipse-chemclipse/chemclipse/pull/2438)
* Added vector graphics export (PDF/SVG) for mass spectra plots. [OpenChrom#710](https://github.com/OpenChrom/openchrom/pull/710) [ChemClipse#2443](https://github.com/eclipse-chemclipse/chemclipse/pull/2443/)
* Added more subtle chart grid colors in dark mode. [SWTChart#509](https://github.com/eclipse-swtchart/swtchart/pull/509) [ChemClipse#2460](https://github.com/eclipse-chemclipse/chemclipse/pull/2460) [ChemClipse#2456](https://github.com/eclipse-chemclipse/chemclipse/pull/2456) [ChemClipse#2451](https://github.com/eclipse-chemclipse/chemclipse/pull/2451) [ChemClipse#2444](https://github.com/eclipse-chemclipse/chemclipse/pull/2444)
* Added connected highlighting in Fold Change plot. [ChemClipse#2459](https://github.com/eclipse-chemclipse/chemclipse/pull/2459)
* Added feature selection to Fold Change plot. [ChemClipse#2457](https://github.com/eclipse-chemclipse/chemclipse/pull/2457)
* Added an audit trail for MALDI-TOF MS spectra processing. [ChemClipse#2455](https://github.com/eclipse-chemclipse/chemclipse/pull/2455) [#](https://github.com/eclipse-chemclipse/chemclipse/pull/2449)
* Added ions from centroided spectra in MALDI-TOF MS peak list. [ChemClipse#2452](https://github.com/eclipse-chemclipse/chemclipse/pull/2452)
* Added improved dark mode themeing for MALDI-TOF MS gel view. [ChemClipse#2442](https://github.com/eclipse-chemclipse/chemclipse/pull/2442)
* Added support for multiple MALDI-TOF MS spectra per `.mzML` file. [ChemClipse#2440](https://github.com/eclipse-chemclipse/chemclipse/pull/2440)
* Added support for reading (compressed) `.mzXML` 3.0+ MALDI-TOF MS mass spectra. [ChemClipse#2439](https://github.com/eclipse-chemclipse/chemclipse/pull/2439)
* Added plot limits to the Fold Change plot. [ChemClipse#2436](https://github.com/eclipse-chemclipse/chemclipse/pull/2436/)

# 1.5.25
* Added PCA fold change plot. [ChemClipse#2434](https://github.com/eclipse-chemclipse/chemclipse/pull/2434) [ChemClipse#2433](https://github.com/eclipse-chemclipse/chemclipse/pull/2433) [ChemClipse#2428](https://github.com/eclipse-chemclipse/chemclipse/pull/2428) [ChemClipse#2425](https://github.com/eclipse-chemclipse/chemclipse/pull/2425)
* Fixed missing scans for MS/MS for mzXML version 2. [ChemClipse#2431](https://github.com/eclipse-chemclipse/chemclipse/pull/2431)
* Fixed a crash when loading chromatograms with empty scans in mzXML. [ChemClipse#2427](https://github.com/eclipse-chemclipse/chemclipse/pull/2427)

# 1.5.24
* Fixed missing user log-in on commercial plug-in installation.
* Fixed inconsistent language for users from Germany.
* Fixed Windows certificate store problems. [OpenChrom#700](https://github.com/OpenChrom/openchrom/pull/700)
* Fixed missing hydrogens and added an option to disable atom coloring. [OpenChrom#705](https://github.com/OpenChrom/openchrom/pull/705)
* Fixed a crash on undo selection in charts. [SWTChart#495](https://github.com/eclipse-swtchart/swtchart/issues/495)
* Added support for high-resolution mass traces. [OpenChrom#703](https://github.com/OpenChrom/openchrom/pull/703) [ChemClipse#2420](https://github.com/eclipse-chemclipse/chemclipse/issues/2420) [ChemClipse#2418](https://github.com/eclipse-chemclipse/chemclipse/pull/2418) [ChemClipse#](https://github.com/eclipse-chemclipse/chemclipse/pull/2412)
* Added settings to to select the detector type and the review offset left and right. [OpenChrom#706](https://github.com/OpenChrom/openchrom/issues/706)
* Added `Enforce Full Time Range` and `Separate Traces` to `High Resolution Chromatogram Filter`. [ChemClipse#2421](https://github.com/eclipse-chemclipse/chemclipse/issues/2421)
* Added support for setting baseline based on MS traces. [ChemClipse#2386](https://github.com/eclipse-chemclipse/chemclipse/issues/2386)
* Added a :small_red_triangle: symbol for molecular ion and add molecular weight to reference chromatogram details in `Scan Comparison`. [ChemClipse#2414](https://github.com/eclipse-chemclipse/chemclipse/pull/2414)

# 1.5.23
This release now matches the open-source code base. All proprietary add-ons are included via in-app downloads.
* Added Java runtime provided by Eclipse JustJ, replacing our distribution. [OpenChrom#694](https://github.com/OpenChrom/openchrom/pull/694)
* Added NIST MS SEARCH .db converter as a download. [OpenChrom#693](https://github.com/OpenChrom/openchrom/pull/693)
  * This is required for `Scan Comparison` when using the legacy `NIST (external)` peak identificator. 
* Added an experimental fix for Windows certificate store problems. [OpenChrom#692](https://github.com/OpenChrom/openchrom/pull/692)
* Added target transfer by retention index. [ChemClipse#2402](https://github.com/eclipse-chemclipse/chemclipse/issues/2402)
* Added an error message when the chromatogram import fails during batch process. [ChemClipse#2390](https://github.com/eclipse-chemclipse/chemclipse/pull/2390)
* Fixed Wikidata and BLAST web queries not setting user agents. [ChemClipse#2393](https://github.com/eclipse-chemclipse/chemclipse/pull/2393)
* Fixed startup performance. [ChemClipse#2397](https://github.com/eclipse-chemclipse/chemclipse/pull/2397), [ChemClipse#2398](https://github.com/eclipse-chemclipse/chemclipse/pull/2398), [ChemClipse#2388](https://github.com/eclipse-chemclipse/chemclipse/pull/2388)
* Fixed a crash when reading mzXML MS/MS chromatograms without collision energy. [ChemClipse#2395](https://github.com/eclipse-chemclipse/chemclipse/pull/2395)
* Fixed a small resource leak in the PCA perspective. [ChemClipse#2396](https://github.com/eclipse-chemclipse/chemclipse/pull/2396)
* Fixed a performance regression during startup. [OpenChrom#698](https://github.com/OpenChrom/openchrom/pull/698)

# 1.5.22
* Added queued nucleotide BLAST back as a chromatogram identifier. [OpenChrom#685](https://github.com/OpenChrom/openchrom/pull/685) [ChemClipse#685](https://github.com/OpenChrom/openchrom/pull/685)
* Added retention time markers by default in chromatogram editor. [ChemClipse#2380](https://github.com/eclipse-chemclipse/chemclipse/issues/2380)
* Added a filter to clear the calculated target penalties based on RI. [ChemClipse#2382](https://github.com/eclipse-chemclipse/chemclipse/issues/2382)
* Fixed a crash in mzML when the source file is not available. [ChemClipse#2371](https://github.com/eclipse-chemclipse/chemclipse/pull/2371)
* Fixed chromatogram CSV report ignoring some placeholders. [ChemClipse#2383](https://github.com/eclipse-chemclipse/chemclipse/issues/2383)
* Fixed chromatogram not be shown as changed when peaks were deleted in the Peak List. [ChemClipse#2385](https://github.com/eclipse-chemclipse/chemclipse/pull/2385)

# 1.5.21
* Updated Retention Time Matcher Filter [ChemClipse#2366](https://github.com/eclipse-chemclipse/chemclipse/pull/2366)
  * `Match Partly` option for previous behavior.
  * Added `Separation Column (Fallback)` when there is no match.
  * Added `Retention Index Option`: Auto (Best Match), Min/Max, Mean/Median.
  * Added `Delete Unrelated Indices` to clear non-matches from the list.
* Fixed `Scan Subtraction` showing mass spectra from previous sessions. [ChemClipse#2364](https://github.com/eclipse-chemclipse/chemclipse/pull/2364)
* Fixed a crash when saving mzML in case the importing converter did not set the input file. [ChemClipse#2362](https://github.com/eclipse-chemclipse/chemclipse/pull/2362)
* Fixed the same potential crash in AnIML converter. [OpenChrom#683](https://github.com/OpenChrom/openchrom/pull/683)
* Added database reference ID and RI to `Peaks Identifications Report` [ChemClipse#2335 ](https://github.com/eclipse-chemclipse/chemclipse/pull/2335)
* Fixed a selection mix-up when highlighting variables in PCA. [ChemClipse#2360](https://github.com/eclipse-chemclipse/chemclipse/pull/2360)

# 1.5.20
* Fixed Asset Installer staying disabled. [ChemClipse#2331](https://github.com/eclipse-chemclipse/chemclipse/pull/2331)
* Fixed twitchy :question: help buttons. [ChemClipse#2334](https://github.com/eclipse-chemclipse/chemclipse/pull/2334)
* Fixed settings dialog with file selection not being finishable with <kbd>⏎</kbd>. [ChemClipse#2336](https://github.com/eclipse-chemclipse/chemclipse/pull/2336)
* Fixed deselected samples showing up in PCA feature table. [ChemClipse#2328](https://github.com/eclipse-chemclipse/chemclipse/pull/2328)

# 1.5.19
* Template Peak Detector - add check and auto adjust [OpenChrom#677](https://github.com/OpenChrom/openchrom/pull/677)
* Remove runtime requirement on org.osgi.service.component.annotations [OpenChrom#676](https://github.com/OpenChrom/openchrom/pull/676)
* Detector & Review UI - enabled CB peak detector option [OpenChrom#675](https://github.com/OpenChrom/openchrom/pull/675)
* PCA, allow group names as column labels in feature table [ChemClipse#2327](https://github.com/eclipse-chemclipse/chemclipse/pull/2327)
* Scan Range Delete Filter [ChemClipse#2326](https://github.com/eclipse-chemclipse/chemclipse/pull/2326)
* Peak Range Delete Filter [ChemClipse#2325](https://github.com/eclipse-chemclipse/chemclipse/pull/2325)
* PCA, fix update highlighted features in feature table [ChemClipse#2324](https://github.com/eclipse-chemclipse/chemclipse/pull/2324)
* PCA, force data reload when switching between multiple PCA Editors [ChemClipse#2323](https://github.com/eclipse-chemclipse/chemclipse/pull/2323)
* AbstractUpdater, reset initialUpdate on unloadData() [ChemClipse#2322](https://github.com/eclipse-chemclipse/chemclipse/pull/2322)
* PCA, refactor event handling [ChemClipse#2321](https://github.com/eclipse-chemclipse/chemclipse/pull/2321)
* PCA, descriptive statistics for features [ChemClipse#2320](https://github.com/eclipse-chemclipse/chemclipse/pull/2320)

# 1.5.18
* Detector & Review UI - enabled CB peak detector option [OpenChrom#674](https://github.com/OpenChrom/openchrom/pull/674)
* AMDIS - fix setting 'Adjacent Peak Subtraction' [OpenChrom#672](https://github.com/OpenChrom/openchrom/pull/672)
* Move dependencies into host plug-ins [OpenChrom#671](https://github.com/OpenChrom/openchrom/pull/671)
* Revert POI to 4.28 orbit version [OpenChrom#670](https://github.com/OpenChrom/openchrom/pull/670)
* Remove GradientCanvas [OpenChrom#669](https://github.com/OpenChrom/openchrom/pull/669)
* Fix SWT Resources disposal runtime warnings in installer [OpenChrom#668](https://github.com/OpenChrom/openchrom/pull/668)
* Comparison Spectrum - enable to subtract/identify dynamically [ChemClipse#2319](https://github.com/eclipse-chemclipse/chemclipse/pull/2319)
* PCA, Add Evaluation as generic base of EvaluationPCA [ChemClipse#2318](https://github.com/eclipse-chemclipse/chemclipse/pull/2318)
* Peak Target - Penalty Calculation Filter [ChemClipse#2316](https://github.com/eclipse-chemclipse/chemclipse/pull/2316)
* PCA, add type to EvaluationPCA to remove wildcard types downstream [ChemClipse#2314](https://github.com/eclipse-chemclipse/chemclipse/pull/2314)
* PCA, refactor, cleanup SVD [ChemClipse#2313](https://github.com/eclipse-chemclipse/chemclipse/pull/2313)
* Classifier Support - clear set and offer convenient update option [ChemClipse#2312](https://github.com/eclipse-chemclipse/chemclipse/pull/2312)
* PCA, fix error when dialing pc selector in score and loading plots [ChemClipse#2311](https://github.com/eclipse-chemclipse/chemclipse/pull/2311)
* PCA, facilitate pre-processing with centering but no scaling [ChemClipse#2310](https://github.com/eclipse-chemclipse/chemclipse/pull/2310)
* Scan Comparison - improve handling [ChemClipse#2309](https://github.com/eclipse-chemclipse/chemclipse/pull/2309)
* PCA, switch FeatureList between original and pre-processed data [ChemClipse#2308](https://github.com/eclipse-chemclipse/chemclipse/pull/2308)
* PCA, fix and minor improvement for Feature List [ChemClipse#2307](https://github.com/eclipse-chemclipse/chemclipse/pull/2307)
* PCA, clarify pre-process method descriptions, fix range scaling [ChemClipse#2306](https://github.com/eclipse-chemclipse/chemclipse/pull/2306)
* PCA, variance plot y-axis fixed range 0 -> 1 [ChemClipse#2304](https://github.com/eclipse-chemclipse/chemclipse/pull/2304)
* Harmonize methods to shift/scale series [SWTChart#478](https://github.com/eclipse-swtchart/swtchart/issues/478)
* Demo Bar Chart with negative and positive x values [SWTChart#477](https://github.com/eclipse-swtchart/swtchart/issues/477)

# 1.5.17
* Added an icon to the installer UI search field. [OpenChrom#667](https://github.com/OpenChrom/openchrom/pull/667)
* Added a switch for peak type in Template Review UI. [OpenChrom#665](https://github.com/OpenChrom/openchrom/issues/665)
* Added an option to append identification results of an optimized scan to be added to a selected peak. [ChemClipse#2296](https://github.com/eclipse-chemclipse/chemclipse/issues/2296)
* Fixed graphical glitches in installer UI. [OpenChrom#666](https://github.com/OpenChrom/openchrom/pull/666) [OpenChrom#669](https://github.com/OpenChrom/openchrom/pull/669) [OpenChrom#664](https://github.com/OpenChrom/openchrom/pull/664)
* Fixed performance problems in the installer UI. [OpenChrom#668](https://github.com/OpenChrom/openchrom/pull/668) [OpenChrom#663](https://github.com/OpenChrom/openchrom/pull/663)
* Fixed a typo in German localization. [SWTChart#476](https://github.com/eclipse-swtchart/swtchart/issues/476)
* Fixed `.ocb` scan interval calculation. [ChemClipse#2288](https://github.com/eclipse-chemclipse/chemclipse/issues/2288) [ChemClipse#2289](https://github.com/eclipse-chemclipse/chemclipse/pull/2289) [ChemClipse#2291](https://github.com/eclipse-chemclipse/chemclipse/pull/2291)
* Fixed scan density filter interpolating incorrectly. [ChemClipse#2290](https://github.com/eclipse-chemclipse/chemclipse/issues/2290)
* Fixed a crash when exporting into Excel sheets. [ChemClipse#2302](https://github.com/eclipse-chemclipse/chemclipse/pull/2302)

# 1.5.16
* Removed support for embedding LibreOffice/OpenOffice. [ChemClipse#2286](https://github.com/eclipse-chemclipse/chemclipse/pull/2286/)
* Fixed startup performance problems. [ChemClipse#2280](https://github.com/eclipse-chemclipse/chemclipse/pull/2280), [ChemClipse#2284](https://github.com/eclipse-chemclipse/chemclipse/pull/2284)
* Fixed baseline not disappearing after releasing <kbd>CTRL</kbd> too early in Peak Detector UI. [OpenChrom#653](https://github.com/OpenChrom/openchrom/issues/653)
* Added support for left-to-right baseline detection in Peak Detector UI. [OpenChrom#654](https://github.com/OpenChrom/openchrom/issues/654)
* Added a new online molecular formula display option based on CACTUS. [ChemClipse#2279](https://github.com/eclipse-chemclipse/chemclipse/pull/2279)
* Added an option to delete targets by level as in best hit, second-best hit etc. [ChemClipse#2275](https://github.com/eclipse-chemclipse/chemclipse/pull/2275)
* Added more decimal places for high-resolution tandem MS in Scan Table. [ChemClipse#2273](https://github.com/eclipse-chemclipse/chemclipse/pull/2273)

# 1.5.15
* PCA, add cross validation in UI [ChemClipse#2271](https://github.com/eclipse-chemclipse/chemclipse/pull/2271)

# 1.5.14
* Fixed a crash in PCA evaluation. [ChemClipse#2270](https://github.com/eclipse-chemclipse/chemclipse/pull/2270)
* Fixed TIC using the same color when displayed in conjunction with other overlays. [ChemClipse#2238](https://github.com/eclipse-chemclipse/chemclipse/pull/2238)
* Fixed selection filter in PCA feature list. [ChemClipse#2266](https://github.com/eclipse-chemclipse/chemclipse/pull/2266)
* Fixed a crash when the targets tab is not initialized. [ChemClipse#2240](https://github.com/eclipse-chemclipse/chemclipse/pull/2240)
* Fixed startup performance problems. [ChemClipse#2268](https://github.com/eclipse-chemclipse/chemclipse/pull/2268), [ChemClipse#2262](https://github.com/eclipse-chemclipse/chemclipse/pull/2262), [ChemClipse#2264](https://github.com/eclipse-chemclipse/chemclipse/pull/2264)
* Added PCA cross-validation option. [ChemClipse#2269](https://github.com/eclipse-chemclipse/chemclipse/pull/2269)
* Added a button to filter selected features in PCA perspective. [ChemClipse#2248](https://github.com/eclipse-chemclipse/chemclipse/pull/2248)
* Added various small performance improvements. [ChemClipse#2244](https://github.com/eclipse-chemclipse/chemclipse/pull/2244)

# 1.5.13
* Fixed Peak Review behavior with split peaks sharing the same CAS registry number. [OpenChrom#648](https://github.com/OpenChrom/openchrom/pull/648)
* Fixed TIC color in conjunction with other chromatogram overlays. [ChemClipse#2238](https://github.com/eclipse-chemclipse/chemclipse/pull/2238)
* Fixed editing for long sample name in PCA perspective. [ChemClipse#2235](https://github.com/eclipse-chemclipse/chemclipse/pull/2235)

# 1.5.12
* Easier plug-in installation [OpenChrom#645](https://github.com/OpenChrom/openchrom/issues/645)
* Update NetCDF to version 5.8 [OpenChrom#635](https://github.com/OpenChrom/openchrom/issues/635)
* Rich Text Editor - handle SWTException [ChemClipse#2233](https://github.com/eclipse-chemclipse/chemclipse/pull/2233)
* PCA, cross-validation by default off [ChemClipse#2232](https://github.com/eclipse-chemclipse/chemclipse/pull/2232)
* PCA, separate cross-validation from processor [ChemClipse#2231](https://github.com/eclipse-chemclipse/chemclipse/pull/2231)
* Fix chromatogram not being marked as dirty* when a reference chromatogram is added [ChemClipse#2230](https://github.com/eclipse-chemclipse/chemclipse/pull/2230)
* pca, include cv into results [ChemClipse#2229](https://github.com/eclipse-chemclipse/chemclipse/pull/2229)
* PCA, opls cross validation calc, all components [ChemClipse#2225](https://github.com/eclipse-chemclipse/chemclipse/pull/2225)
* Add Icons - intensity range / optimize pattern [ChemClipse#2224](https://github.com/eclipse-chemclipse/chemclipse/pull/2224)
* Migrate to Java 21 [SWTChart#464](https://github.com/eclipse/swtchart/issues/464)

# 1.5.11
* Added PCA filter distribution. [ChemClipse#2216](https://github.com/eclipse-chemclipse/chemclipse/pull/2216/), [ChemClipse#2220](https://github.com/eclipse-chemclipse/chemclipse/pull/2220/), [ChemClipse#2222](https://github.com/eclipse-chemclipse/chemclipse/pull/2222/)
* Fixed signal-to-noise (s/n) not be automatically calculated for chromatograms. [ChemClipse#2208](https://github.com/eclipse-chemclipse/chemclipse/issues/2208)
* Fixed PCA quick start tiles imbalance. [ChemClipse#2219](https://github.com/eclipse-chemclipse/chemclipse/pull/2219)
* Fixed :camera: screenshot staying all white on Linux with KDE on Wayland. [ChemClipse#1994](https://github.com/eclipse-chemclipse/chemclipse/issues/1994)
* Fixed settings inside dropdown boxes not getting properly reset. [ChemClipse#2213](https://github.com/eclipse-chemclipse/chemclipse/issues/2213)

# 1.5.10
* Added experimental support for the RDX3 `.RData` format. [OpenChrom#633](https://github.com/OpenChrom/openchrom/issues/633)
* Added updated labels to differentiate OPLS from PCA variants [ChemClipse#2203](https://github.com/eclipse-chemclipse/chemclipse/pull/2203)
* Added a message when the sample exists in database file. [ChemClipse#2202](https://github.com/eclipse-chemclipse/chemclipse/pull/2202)
* Added a right-click function to PCA apply selection to classification column. [ChemClipse#2201](https://github.com/eclipse-chemclipse/chemclipse/pull/2201)
* Added cross-validation to PCA data collection. [ChemClipse#2193](https://github.com/eclipse-chemclipse/chemclipse/pull/2193)
* Fixed PCA score plot from un-zooming on sample highlight. [ChemClipse#2200](https://github.com/eclipse-chemclipse/chemclipse/pull/2200)
* Fixed sorting in PCA sample table. [ChemClipse#2199](https://github.com/eclipse-chemclipse/chemclipse/pull/2199)
* Fixed press, ss and q2 not being calculated for OPLS. [ChemClipse#2198](https://github.com/eclipse-chemclipse/chemclipse/pull/2198)

# 1.5.9
* Fixed decimal places in Scan Chart for nominal masses. [ChemClipse#2178](https://github.com/eclipse-chemclipse/chemclipse/pull/2178)
* Fixed switching columns not setting chromatogram as changed. [ChemClipse#2179](https://github.com/eclipse-chemclipse/chemclipse/issues/2179) [ChemClipse#2182](https://github.com/eclipse-chemclipse/chemclipse/pull/2182)
* Fixed noise getting calculated too often, causing performance problems. [ChemClipse#2177](https://github.com/eclipse-chemclipse/chemclipse/issues/2177) [ChemClipse#2189](https://github.com/eclipse-chemclipse/chemclipse/pull/2189)
* Fixed a crash when calculating S/N. [ChemClipse#2176](https://github.com/eclipse-chemclipse/chemclipse/issues/2176)

# 1.5.8
* Updated to EPLv2. [ChemClipse#2136](https://github.com/eclipse-chemclipse/chemclipse/pull/2136), [OpenChrom#628](https://github.com/OpenChrom/openchrom/issues/628)
* Fixed Peak/Scan list not clearing when deleting peaks. [ChemClipse#2172](https://github.com/eclipse-chemclipse/chemclipse/pull/2172)
* Handle Rich Text Editor / Text uniquely [ChemClipse#2170](https://github.com/eclipse-chemclipse/chemclipse/pull/2170)
* Fixed inconsistent duplicated target highlighter in Peak/Scan list. [ChemClipse#2169](https://github.com/eclipse-chemclipse/chemclipse/pull/2169)
* Read the mzML spectrum ID. [ChemClipse#2168](https://github.com/eclipse-chemclipse/chemclipse/pull/2168)
* Fixed HTML color rgba function. [ChemClipse#2167](https://github.com/eclipse-chemclipse/chemclipse/pull/2167)
* Forward processing infos. [ChemClipse#2166](https://github.com/eclipse-chemclipse/chemclipse/pull/2166)

# 1.5.7
* Added multi-core support to `.msl`/`.msp` reader. [ChemClipse#2165](https://github.com/eclipse-chemclipse/chemclipse/pull/2165)
* Added update site for Agilent OpenLab HPLC-DAD import converters. [OpenChrom#592](https://github.com/OpenChrom/openchrom/issues/592)
* Added feedback messages from chromatogram classifiers. [ChemClipse#2166](https://github.com/eclipse-chemclipse/chemclipse/pull/2166)
* Added [MassBank](https://github.com/MassBank/) release 2024.11 for use with the NIST DB connector. [Marketplace](https://lablicate.com/marketplace/extensions/massbank-2024-11)

# 1.5.6
* Added a report settings to open template report after generation. [OpenChrom#624](https://github.com/OpenChrom/openchrom/issues/624)
* Added a report setting to open calibration files after generation. [ChemClipse#2159](https://github.com/eclipse-chemclipse/chemclipse/issues/2159)
* Added a scale in % for PDF/SVG/EPS chart exports. [OpenChrom#621](https://github.com/OpenChrom/openchrom/issues/621)
* Fixed breakages with empty named traces. [ChemClipse#2162](https://github.com/eclipse-chemclipse/chemclipse/issues/2162)
* Removed support for the internal MassBank text format. [ChemClipse#2163](https://github.com/eclipse-chemclipse/chemclipse/pull/2163)
* Added InChI fields to the `.msp` import and display reference IDs from MassBank. [ChemClipse#2160](https://github.com/eclipse-chemclipse/chemclipse/pull/2160)
* Added a right-click context menu on the Scan Chart copy to clipboard button. [ChemClipse#2161](https://github.com/eclipse-chemclipse/chemclipse/issues/2161)
* Added a button to subtract library mass spectra selected peaks. [ChemClipse#2157](https://github.com/eclipse-chemclipse/chemclipse/pull/2157)
* Added support for filtering long PCA formats by other longs formats. [ChemClipse#2158](https://github.com/eclipse-chemclipse/chemclipse/pull/2158)
* Added support for m/z traces for time ranges. [ChemClipse#2156](https://github.com/eclipse-chemclipse/chemclipse/issues/2156)
* Fixed already detected peaks not getting sorted by retention time using the retention index wizard. [ChemClipse#2155](https://github.com/eclipse-chemclipse/chemclipse/pull/2155)
* Added a Scan Density Filter that allows modify chromatogram to a fixed scans per second. [ChemClipse#2154](https://github.com/eclipse-chemclipse/chemclipse/issues/2154)
* Added a :red_square: duplicate targets highlighter to the Peak/Scan list. [ChemClipse#2153](https://github.com/eclipse-chemclipse/chemclipse/pull/2153)
* Removed the Sample Quant report wizard. [ChemClipse#2152](https://github.com/eclipse-chemclipse/chemclipse/issues/2152)
* Fixed settings with file dialog not being appliable via keyboard <kbd>⏎</kbd>. [ChemClipse#2150](https://github.com/eclipse-chemclipse/chemclipse/pull/2150)
* Fixed empty pages in RI calibration wizard. [ChemClipse#2149](https://github.com/eclipse-chemclipse/chemclipse/issues/2149)

# 1.5.5 :dragon: 
* Added custom layouts to chart PDF export. [OpenChrom#620](https://github.com/OpenChrom/openchrom/issues/620), [SWTChart#451](https://github.com/eclipse/swtchart/issues/451)
* Fixed invisible pages in RI wizard. [ChemClipse#2149](https://github.com/eclipse-chemclipse/chemclipse/issues/2149)
* Fixed missing circles in PDF export. [SWTChart#449](https://github.com/eclipse/swtchart/issues/449),  [SWTChart#450](https://github.com/eclipse/swtchart/pull/450)

# 1.5.4
* Added an identified scan whenever a peak transfer is not possible. [OpenChrom#619](https://github.com/OpenChrom/openchrom/pull/619)
* Added an Isotope Distribution Calculator. [OpenChrom#618](https://github.com/OpenChrom/openchrom/pull/618)
* Added support for samples with two different classifications for OPLS. [ChemClipse#2148](https://github.com/eclipse-chemclipse/chemclipse/pull/2148) [ChemClipse#2147](https://github.com/eclipse-chemclipse/chemclipse/pull/2147)
* Fixed RI calculator embedded not focussing the table in a hotkey aware manner. [ChemClipse#2143](https://github.com/eclipse-chemclipse/chemclipse/pull/2143)
* Fixed key :keyboard: bindings not persisting when closing chromatogram editors. [ChemClipse#2142](https://github.com/eclipse-chemclipse/chemclipse/pull/2142)

# 1.5.3
* Added a read-only HPLC-FLD data model. [ChemClipse#2139](https://github.com/eclipse-chemclipse/chemclipse/pull/2139)
* Added a Water Empower HPLC-FLD converter. [OpenChrom#616](https://github.com/OpenChrom/openchrom/pull/616)
* Fixed umlaut problems in RTF parsing. [ChemClipse#2140](https://github.com/eclipse-chemclipse/chemclipse/issues/2140)
* Fixed unsuitable MALDI-TOF MS filters appearing for profile/centroid spectra. [ChemClipse#2125](https://github.com/eclipse-chemclipse/chemclipse/pull/2125) 

# 1.5.2
* Fixed infinite peak transfer producing ghost peaks. [OpenChrom#613](https://github.com/OpenChrom/openchrom/pull/613)
* Fixed peak detection selection line not vanishing. [OpenChrom#142](https://github.com/OpenChrom/openchrom/issues/142), [ChemClipse#2132](https://github.com/eclipse-chemclipse/chemclipse/issues/2132)
* Added dynamic memory management. [ChemClipse#2137](https://github.com/eclipse-chemclipse/chemclipse/pull/2137)
* Added a unified column selection combo box. [ChemClipse#2134](https://github.com/eclipse-chemclipse/chemclipse/issues/2134)
* Added literature citations to chromatogram identifier. [ChemClipse#2131](https://github.com/eclipse-chemclipse/chemclipse/pull/2131), [OpenChrom#611](https://github.com/OpenChrom/openchrom/pull/611)

# 1.5.1
* Fixed missing localization labels. [ChemClipse#2123](https://github.com/eclipse-chemclipse/chemclipse/pull/2123)
* Added a settings dialog to MALDI identifiers. [ChemClipse#2121](https://github.com/eclipse-chemclipse/chemclipse/pull/2121)
* Added an identification results view to the MALDI-TOF MS perspective. [ChemClipse#2120](https://github.com/eclipse-chemclipse/chemclipse/pull/2120)
* Added support for overlaying the same MALDI-TOF MS spectra multiple times for comparison. [ChemClipse#2119](https://github.com/eclipse-chemclipse/chemclipse/pull/2119)
* Added the process method toolbar to MALDI-TOF MS spectra. [ChemClipse#2118](https://github.com/eclipse-chemclipse/chemclipse/pull/2118)
* Added literature references to MALDI-TOF MS spectra. [ChemClipse#2116](https://github.com/eclipse-chemclipse/chemclipse/pull/2116)

# 1.5.0
see [[1.5.0]]

# 1.4.0
see [[1.4.0]]
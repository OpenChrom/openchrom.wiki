This page provides information how to use OpenChrom for external calibration.

# Quantitation ESTD (External Standards)

In this case, an example for one peak is shown. It's also possible to use several peaks as external standards.

Select a chromatogram and open the method toolbar:

![estd](pics/estd-01.png)

Select the method directory:

![estd](pics/estd-02.png)

Select a process method name:

![estd](pics/estd-03.png)

Add the peak detector template:

![estd](pics/estd-04.png)

Use specific settings:
1.75 | 1.96 | VV | 43,86,41,58,71,39,27,42,44,38,26,87,40,55,53 | true |

The detector tries to detect a peak with the following options:

Retention time range: 1.75 - 1.96 minutes
Modus: VV (valley-valley)
Traces: 43,86, ... (if empty the TIC is taken)
Optimize the peak: true

![estd](pics/estd-05.png)

Select the template peak identifier:

![estd](pics/estd-06.png)

Use specific settings:
1.75 | 1.96 | Pentanone | 107-87-9 | Cocoa | Johanna | | 43,86,41,58,71 | 

The identifier tries to set the peak target with the following options:

Retention time range: 1.75 - 1.96 minutes
Name: Pentanone
CAS: 107-87-9
Comment: Cocoa
Contributor: Johanna
ReferenceID: empty
Traces: 43,86,41,58,71 (all traces must be available to set the target - leave empty when just using the RT)

![estd](pics/estd-07.png)

Integrate the peak:

![estd](pics/estd-08.png)

Don't include the background:

![estd](pics/estd-09.png)

Export the chromatogram as an *.ocb file:

![estd](pics/estd-10.png)

Select the directory to export the data:

![estd](pics/estd-11.png)

Create a batch process:

![estd](pics/estd-12.png)

Project name:

![estd](pics/estd-13.png)

Batch process name:

![estd](pics/estd-14.png)

Add chromatograms to process and load the process entries:

![estd](pics/estd-15.png)

Execute the batch job:

![estd](pics/estd-16.png)

When finished, the *.ocb files are listed in the export folder:

![estd](pics/estd-17.png)

Load the files and activate the peak/scan list:

![estd](pics/estd-18.png)

Create an external standards database:

![estd](pics/estd-19.png)

Give it a name and select a folder to save the database:

![estd](pics/estd-20.png)

Open the settings and select the database:

![estd](pics/estd-21.png)

Select the external standards and add them to the database:

![estd](pics/estd-22.png)

Type in a concentration and concentration unit:

![estd](pics/estd-23.png)

Peaks with the same name "Pentanone" and concentration unit are matched automatically:

![estd](pics/estd-24.png)

Open the database, activate the external standards parts and execute the response factor calculation:

![estd](pics/estd-25.png)

Save the database:

![estd](pics/estd-26.png)

Select the chromatogram to quantify and run the peak quantifier (ESTD):

![estd](pics/estd-27.png)

Activate the quantitation result parts and select the concentration:

![estd](pics/estd-28.png)



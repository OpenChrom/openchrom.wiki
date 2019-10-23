This pages provides you with some information on how to pre-process NMR data using OpenChrom.

# From a FID signal to a NMR-Spektrum

0. Start OpenChrom Communtiy Edition and select the *NMR-Perspective*. If the perspective is not available, it can be added via *+Add shortcut*.

    ![start-oc](pics/openchrom-nmr-start.png)

    ![nmr-perspective](pics/openchrom-nmr-perspective.png)

0. Select in the *NMR Data Explorer* on the left a folder containing FID/NMR data. In this case, a folder containing multiple Bruker measurements is shown. One Bruker measurement is selected. The view in the middle updates showing the FID. A list on the right shows all available signals and spectra (`fid`, `1r`, `1i`).

    ![nmr-perspective](pics/fid-open.png)

0. Via a context-menu, you have the option to perform different operations on the data. Suitable processing steps are available for FID signals and NMR spectra. Right now, all choices are available, so it is completely up to the user, if the selected processing makes sense on the selected data.

    ![context-menu](pics/context-menu.png)

0. The final NMR-spectrum could look like this:

    ![processed](pics/processed.png)

This workflow currently does not require any settings provided by the user. All required aquisition and processing parameters are read from the input files directly.

Likewise, there is currently no user-interaction possible for the different processing steps.

## Batch-processing

The following screenshots illustrate NMR-batch-processing on the example of JCamp-DX files.

     ![batch](pics/batch-01.png)
     
     ![batch](pics/batch-02.png)
     
     ![batch](pics/batch-03.png)
     
     ![batch](pics/batch-04.png)
     
     ![batch](pics/batch-05.png)
     
     ![batch](pics/batch-06.png)
     
     ![batch](pics/batch-07.png)
     
     ![batch](pics/batch-08.png)
     
     ![batch](pics/batch-09.png)
     
     ![batch](pics/batch-10.png)
     
     ![batch](pics/batch-11.png)
     
     ![batch](pics/batch-12.png)
     
     ![batch](pics/batch-13.png)
     
     ![batch](pics/batch-14.png)
          
---

OpenChrom's NMR-processors are also available as [KNIME](https://www.knime.com/) nodes. Please refer to [this project](https://github.com/OpenChrom/knimeconnector) for more information.


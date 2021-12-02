# OpenChrom® Analytics Edition

0. Download the Eclipse Installer:

    [Eclipse Installer](https://www.eclipse.org/downloads)

0. Install the "Eclipse IDE for RCP and RAP Developers" package:

    ![pics/eclipse-installer-02.png](pics/eclipse-installer-01.png)

    ![pics/eclipse-installer-02.png](pics/eclipse-installer-02.png)

0. Clone the repositories via the "Git Repositories" view in the Eclipse IDE:

    * `git clone git@github.com:OpenChrom/openchrom.git`
    * `git clone git@github.com:OpenChrom/bundlejre.git`

0. The minimal project set you need to run OpenChrom e.g. on Linux is:

    * `net.openchrom.jre.feature`
    * `net.openchrom.jre.linux.gtk.x86_64.feature`
    * `net.openchrom.platform.feature`
    * `net.openchrom.rcp.compilation.community.product`
    * `net.openchrom.targetplatform`

0. You don't need to import all projects into your workspace. We recommend to import only projects you'd like to work with. Use the *Import Existing Projects* Wizard to import bundles into the workspace.

    ![pics/workspace-import-projects-01.png](pics/workspace-import-projects-01.png)

    ![pics/workspace-import-projects-02.png](pics/workspace-import-projects-02.png)

0. Select the specific JRE fragment of your operating system.

0. Select the target platform via the preferences dialog.

    ![pics/target-platform-01.png](pics/target-platform-01.png)

0. All compile errors should be gone.

0. Press the run or debug button to start OpenChrom.

    ![pics/openchrom-welcome-01.png](pics/openchrom-welcome-01.png)


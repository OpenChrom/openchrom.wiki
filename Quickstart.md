# OpenChrom® Analytics Edition

0. Download the Eclipse Installer:

    [Eclipse Installer](https://www.eclipse.org/downloads)

0. Install the "Eclipse IDE for RCP and RAP Developers" package:

0. Clone the repositories via the "Git Repositories" view in the Eclipse IDE:

    * `git clone git@github.com:OpenChrom/openchrom.git`

0. The minimal project set you need to run OpenChrom is:

    * `net.openchrom.platform.feature`
    * `net.openchrom.rcp.compilation.community.product`
    * `net.openchrom.targetplatform`

0. You don't need to import all projects into your workspace. We recommend to import only projects you'd like to work with. Use the *Import Existing Projects* Wizard to import bundles into the workspace.

0. Select the `.target` platform and set it as active.

0. All compile errors should be gone.

0. Select the `.product` and press the run button to start OpenChrom.
# Build and run OpenChrom Community Edition from source

0. Clone the OpenChrom repository: `git clone git@github.com:OpenChrom/openchrom.git`.
0. `cd` into `openchrom` and make sure you are on the `develop` branch: ` git checkout develop`. 
0. Start the [Eclipse RCP IDE](https://www.eclipse.org/downloads/packages/release/oxygen/3a/eclipse-rcp-and-rap-developers) (Photon or newer are recommended), preferably with a fresh workspace.
0. Use the *Import Existing Projects* Wizard to import all project into the workspace. Make sure you select *Search for nested projects* to see all projects.

    ![pics/clean-workspace-01.png](pics/clean-workspace-01.png)
    ![pics/import-existing-projects-01.png](pics/import-existing-projects-01.png)

0. After the import, all projects should appear in your Project Explorer.

    ![pics/workspace-01.png](pics/workspace-01.png)

0. Press <kbd>strg</kbd> + <kbd>shift</kbd> + <kbd>R</kbd> to open the target platform definition.

    ![pics/workspace-01.png](pics/open-target-01.png)

0. Wait until it is resolved and click on *Set as Active Target Platform*.

    ![pics/workspace-01.png](pics/target-set-01.png)

0. All compile errors should be gone.

0. Press <kbd>strg</kbd> + <kbd>shift</kbd> + <kbd>R</kbd> to open the product definition.

    ![pics/open-product-01.png](pics/open-product-01.png)

0. Press the run or debug button to start OpenChrom.

    ![pics/workspace-01.png](pics/openchrom-welcome-01.png)

OpenChrom is now running from sources. You can now import your own Plug-in into the workspace or take a look at the existing sources.

## Minimum Project Setup

You don't need to import all projects into your workspace. We recommend to import only those projects you are also working on.

The minimal project set you need to run OpenChrom is
* `net.openchrom.rcp.compilation.community.product`
* `net.openchrom.targetplatform`

    ![pics/minimal-workspace-01.png](pics/minimal-workspace-01.png)
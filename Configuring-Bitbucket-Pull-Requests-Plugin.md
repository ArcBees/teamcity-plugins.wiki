## Downloading the plugin
Our TeamCity server always have the latest build available as an artifact. You can find it [here](http://teamcity.arcbees.com/repository/download/TeamCityPlugins_CompileMaster/.lastFinished/pullrequests/target/pullrequests.zip)

## Installing the plugin
Please refer to TeamCity's guide on [how to install an external plugin](http://confluence.jetbrains.com/display/TCD8/Installing+Additional+Plugins)

## Creating a build configuration to monitor pull requests
There are two important things to configure :
#### 1. Set the branches of the VCS Root
Set your default branch, and in the **Branch specification** field, enter : `+:refs/heads/*`. Unfortunately, only **git** is supported at the moment
#### 2. Add the Trigger
In the **Build Triggers** section, click on the **Add new trigger** button. If the plugin is correctly installed, you should see a **Bitbucket Pull Request** item in the drop down.

![Configuring the plugin](http://www.ultraimg.com/images/BvAt3.png)

The user name used should have access to comment on pull requests in the repository, as the plugin will use those credentials to write if the build is successful or not.


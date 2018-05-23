# How to setup addon workspace
this require basic knowledge of gradle, java and intellij.

## Video tutorials

[https://www.youtube.com/watch?v=RXTIFdoNA8c&t=1s](Setting up workspace)

[https://www.youtube.com/watch?v=qyF95HwBHa8](Making commands)

## Cloning

You can clone Addon-Workspace from intellij or command line

**Command Line:** `git clone https://github.com/HyperiumClient/Addon-Workspace`

**IntellIJ:** VCS > Checkout from version control > Git > type `https://github.com/HyperiumClient/Addon-Workspace`

## Importing

Import as a gradle project. 
**IMPORTANT:** wrapper version from wrapper task. Click import change after project is loaded.

> **NOTE:** <br />
> Eclipse is not recommended because it is hard to use forgegradle and kotlin with it

## Setting up decompiled workspace

First run gradle task called `setupDecompWorkspace` in Gradle tab > tasks > forgegradle

> **IntelliJ Users** <br />
> Run forgegradle task called `genIntellijRuns` in order for it to generate `Minecraft client` run task. <br />
> Click on task dropdown, Edit configurations and set module of Minecraft client task to <YourProjectName>_main
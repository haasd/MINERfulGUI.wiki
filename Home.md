Welcome to the MINERfulGUI wiki!

# Setup
Do be able to run the current version of the application within eclipse, one has to adjust the overall configuration of the buildpath.

First of all, the source folders have to be adjusted as depicted in the following screenshot.

![grafik](https://user-images.githubusercontent.com/38192736/69913072-78280e00-1433-11ea-8c41-5fd10037b697.png)

As a next step, the libraries also need some changes, i.e., all JAR-Files located in the lib folder of the project have to be added to the classpath, which can be achieved with 'Add JARs'.

![grafik](https://user-images.githubusercontent.com/38192736/69913115-fd132780-1433-11ea-9907-c052f51d12e4.png)

# Build JAR file (WORKAROUND)
Within the project a build.fxbuild is located. This file can be used to create an Ant build.xml, which then can be further configured. In more detail, one needs to set the right JRE (jdk-12.0.1).

After this, the path of the ant-javafx.jar and jfxrt.jar has to be changed to point to the right directory (the paths  vary, i.e. one has to find the right local directory beforehand).

![grafik](https://user-images.githubusercontent.com/38192736/69913310-71e76100-1436-11ea-8780-e229b5b0d2ca.png)

Finally, the ant build can be executed and a runnable JAR file is created.


Welcome to the MINERfulGUI wiki!

# Runnable Jar
A runnable jar file can be downloaded under the this link: https://github.com/haasd/MINERfulGUI/releases/tag/v0.1.2-alpha

# Setup
Do be able to run the current version of the application within eclipse, one has to perform the following steps.

1. Install eclipse. The version used for developing this application was 2019-03 (4.11.0) and can be downloaded here https://www.eclipse.org/downloads/packages/release/2019-03/r. 

2. The source folders have to be adjusted. This can be done by right-clicking the project-folder, selecting build path and then configure build path. Remove all default source folders and select those depicted in the following screenshot.

![grafik](https://user-images.githubusercontent.com/38192736/69913072-78280e00-1433-11ea-8c41-5fd10037b697.png)

3. As a next step, the libraries also need some changes, i.e., all JAR-Files located in the lib folder of the project have to be added to the classpath, which can be achieved with 'Add JARs'. The actual path to the lib folder is MinerfulGUI/lib.

![grafik](https://user-images.githubusercontent.com/38192736/69913115-fd132780-1433-11ea-9907-c052f51d12e4.png)

4. After these adjustments, one has to create run configuration, which can be done by right-clicking the project-folder Run As -> Run configurations... . Select **minerful.MinerFulGuiStarterHelper** as main class. Also make sure that the right execution environment was selected ([Java Platform, Standard Edition 11](https://jdk.java.net/java-se-ri/11).

5. Run the application by clicking on the green arrow.

# Build JAR file
Building JAR file was adjusted and can now be done using Maven clean install, i.e., right-click the project Run As... -> Maven clean and then Run As... -> Maven install. This should create an executable JAR file within the target folder.


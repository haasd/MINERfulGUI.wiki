Welcome to the MINERfulGUI wiki!

# Runnable Jar
A runnable jar file can be downloaded under this link: https://github.com/haasd/MINERfulGUI/releases/tag/v0.1.2-alpha.

# Setup
Do be able to run the current version of the application within eclipse, one has to perform the following steps.

1. Install eclipse. The version used for developing this application was 2019-03 (4.11.0) and can be downloaded here https://www.eclipse.org/downloads/packages/release/2019-03/r. 

2. To be able to build the application one has to install all JAR packages located in the lib folder. This can be done by executing the following commands within the lib folder:
* mvn install:install-file -Dfile=MINERful.jar -DgroupId=MINERful -DartifactId=MINERful -Dversion=0.0.1 -Dpackaging=jar
* mvn install:install-file -Dfile=jfxConverter.jar -DgroupId=org.jfxconverter -DartifactId=jfxconverter -Dversion=1.0 -Dpackaging=jar
* mvn install:install-file -Dfile=DeclareVisualizer.jar -DgroupId=org.processmining.plugins -DartifactId=declareminer -Dversion=1.0 -Dpackaging=jar
* mvn install:install-file -Dfile=OpenXES-20181205.jar -DgroupId=org.deckfour -DartifactId=xes -Dversion=1.0 -Dpackaging=jar

3. After these adjustments, one has to create run configuration, which can be done by right-clicking the project-folder Run As -> Run configurations... . Select **minerful.MinerFulGuiStarterHelper** as main class. Also make sure that the right execution environment was selected ([Java Platform, Standard Edition 11](https://jdk.java.net/java-se-ri/11).

5. Run the application by clicking on the green arrow.

# Build JAR file
Building JAR file was adjusted and can now be done using Maven clean install, i.e., right-click the project Run As... -> Maven clean and then Run As... -> Maven install. This should create an executable JAR file within the target folder.


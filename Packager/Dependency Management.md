# Packager / Dependency Management

When you make an Aion package, you can specifiy required dependencies. These will be added to your program's path automatically.  
An example is jeofetch, the start command for which looks like `java -jar jeofetch.jar %@`, Aion automatically adds `java` to the program's path using the specified dependency `java-temurin-jre:11`.

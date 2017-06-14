## Goal: Circle CI to build a docker container from a uberJar generated with gradle.
The task is being approach in these steps:
* Gradle task to create uberjar
    * Using [this gist](https://gist.github.com/ananthmv/e157a3abd5a1325316bcda1297c4101b) as starting point 
    * [MyKong](https://www.mkyong.com/gradle/gradle-create-a-jar-file-with-dependencies/) also helped
    * [Append 'Kt' to file name](https://discuss.kotlinlang.org/t/jar-file-only-works-with-java-classes-but-not-with-kotlin/1487/2) as suggested in the Kotlin discussion forums
    * We're still missing `META-INF/spring.factories` in running time [6/12]
    * Add jpa [datasource](https://stackoverflow.com/a/26549096/1804846)
    * Gradle has a task for it - [bootRepackage](https://docs.spring.io/spring-boot/docs/current/reference/html/build-tool-plugins-gradle-plugin.html#build-tool-plugins-gradle-repackage-configuration)
* Build the docker container
* Shell script
    * Move jar to working directory
    * Dir will have the docker container file descriptor
    





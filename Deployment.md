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
    * Created the [Dockerfile](https://github.com/sauloaguiar/medical-application/blob/entitiesRefactor/Dockerfile)
    * Followed sample from [postgres](https://github.com/docker-library/postgres/blob/54053ad27ac099abff3d4964bf7460fb9c541d5d/9.6/Dockerfile)
    * Spantree blog post on [docker](https://spantree.net/blog/2015/04/29/10-things-to-know-about-docker.html) and tips to create a [dockerfile](https://spantree.net/blog/2015/04/26/tips-docker.html).
* Shell script
    * Move jar to working directory
    * Dir will have the docker container file descriptor
    





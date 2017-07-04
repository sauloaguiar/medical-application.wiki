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
    * [Docker Compose in 12 minutes](https://www.youtube.com/watch?v=Qw9zlE3t8Ko)
    * [Docker Getting Started](https://docs.docker.com/get-started/) and [Docker-Compose getting started](https://docs.docker.com/compose/gettingstarted/) sections were fundamental to get a better grasp of the overall procedure.
    * This [spring-boot-docker-mysql](https://github.com/jiwhiz/spring-boot-docker-mysql) repo was a good source of knowledge for the whole task.
    * We start both containers (postgres and application) using `docker run` command.
       * For postgres we have: ```docker run --name database -p 8000:5432 -d postgres```
       * For the application, we need to build the container: ```docker build -t application .``` and the start it: ```docker run -p 8080:8080 --link postgres:postgres -v ~/projects/demo:/usr/local/application-data -v ~/.gradle/:/root/.gradle/ application```
    * The values in the ```application.properties``` file were updated to reflect the link address made available by the --link option in the docker run command
* Shell script
    * Calls the gradle tool inside the container to build the application from kotlin source
    * Executes the application
    





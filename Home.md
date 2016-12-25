
----------------------------------
Create Local Cached npm Repository
----------------------------------

**Using [Sonatype Nexus3](https://hub.docker.com/r/sonatype/nexus3/):**

    docker run -d -p 8081:8081 --name nexus sonatype/nexus3

**Using [JFrog Artifactory](https://www.jfrog.com/confluence/plugins/servlet/mobile?contentId=46107883#RunningArtifactoryOSS-ArtifactoryOSSDockerImageContents):**

    docker run -d -p 8081:8081 --name jfrog docker.bintray.io/jfrog/artifactory-oss

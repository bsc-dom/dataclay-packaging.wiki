## VM setup for functional testing

### [FunctionalTesting.pptx](/uploads/5b9a1ce49e104c3966380e9cb9d3a410/FunctionalTesting.pptx)

This section explains the minimum requirements and configuration required to enable a Jenkins system to run functional tests both for Docker scenarios and HPC (currently Mare Nostrum 4).

### System requirements:

* Docker CE: https://docs.docker.com/install/linux/docker-ce/debian/

* Packages (with ``apt install``)
  * jenkins
  * openjdk-8-jdk
  * maven
  * python-pip
  * virtualenv
  * jq

### Jenkins setup

#### Jenkins user
The Jenkins user must be added to Docker group:

``sudo usermod -aG docker jenkins``

Notice that Jenkins must be restarted for changes to take effect.

#### Plugins
* Pipeline
* GIT
* SSH
* Blue Ocean
* ...

#### GIT Credentials
Create a 'deploy token' from GitLab to enable Jenkins to access our repository.

Use the generated user and token as user and password for the credential configuration in Jenkins.

At this point, you can configure a dedicated stage to fetch git changes from the repository. 

For example, assuming that Jenkins generates the ID: 309a9ee6-fa28-4a35-8a7a-8d6baa2c8dc1, this stage could be defined as follows:

```
stage('Prepare') {
   steps {
      script {
         git credentialsId:"309a9ee6-fa28-4a35-8a7a-8d6baa2c8dc1", url:'https://storage.bsc.es/gitlab/object_storage/poas.git'
      }
   }
}
```


Welcome to the cerioscoop-web wiki!

# Continuous delivery setup

Whenever a new addition or modification is pushed to the Master branch, the following happens:

1. travis script is triggered. Configuration is found in .travis.yml
1. travis will trigger maven
  1. maven compiles and performs unit tests
  1. maven creates a build (war file)
  1. maven creates a unit test coverage report (via the jacoco plugin)
1. travis will then create a docker image
1. travis will push the image to docker hub registry (see https://hub.docker.com/r/cerios/cerioscoop/)
1. travis will patch a running server in Google Cloud Engine (via gcloud and kubectl scripts)

The end result is here: ~~http://130.211.61.150/cerioscoop-web~~  NEW: http://104.199.36.68/cerioscoop-web

NOTE: because of reconfiguration of GCE, the ip address has changed.  

~~the image is also pushed to a Softlayer server via Docker Cloud; this is an alternative way of auto deploying
Link is: http://cerioscoop-67ea93db.b932ba52.svc.dockerapp.io/cerioscoop-web~~  
(removed; but still an easier way actually than GCE)


You can see the version that is deployed by inspecting the manifest file. The page also gives info on the database.
The following page shows the manifest file: **http://104.199.36.68/cerioscoop-web/info.jsp**



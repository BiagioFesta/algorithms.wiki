# Prebuilt Docker Image
You can directly download a pre-built *docker* image and run on your machine.
That will avoid you to compile the software on your own or to build the docker image from scratch.

## Download the Image
Simply *pull* the docker image from [docker hub](https://hub.docker.com/r/biagiofesta/algorithms). Run the following command on the terminal:
~~~
docker pull biagiofesta/algorithms
~~~

## Execute the Container
Once the image will be download, you can execute the binaries for testing and benchmarks.

* Launch all tests:
~~~
docker run -it --rm biagiofesta/algorithms /bin/bash -c '${ALGORITHMS_HOME}/bin/algorithms_test'
~~~

* Launch all benchmarks:
~~~
docker run -it --rm biagiofesta/algorithms /bin/bash -c '${ALGORITHMS_HOME}/bin/algorithms_benchmark'
~~~
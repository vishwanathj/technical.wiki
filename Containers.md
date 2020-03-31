 - command to run a container by mounting the current directory as a volume ==> docker run -it -v ${PWD}:/tmp vishwanathj/vish-ansible:16.04 bash

- Docker inside docker ==> 

  A) https://itnext.io/docker-in-docker-521958d34efd E.g; docker run -it -v ~/.ssh:/root/.ssh -v /var/run/docker.sock:/var/run/docker.sock container_image bash

  B) from Mac to Ubuntu container: E.gl docker run -it -v ~/.ssh:/root/.ssh -v /var/run/docker.sock:/var/run/docker.sock -v /usr/local/bin/docker:/usr/bin/docker container_image bash

- A method to copy docker images --> https://stackoverflow.com/questions/23935141/how-to-copy-docker-images-from-one-host-to-another-without-using-a-repository

- http://unitstep.net/blog/2015/12/21/accessing-the-host-filesystem-from-a-docker-container-on-os-x-or-windows/

- Best Practice: https://docs.docker.com/develop/develop-images/dockerfile_best-practices/

- https://thenewstack.io/container-networking-breakdown-explanation-analysis/

- https://thenewstack.io/container-networking-landscape-cni-coreos-cnm-docker/
Microservices
-------------
https://dzone.com/articles/design-patterns-for-microservices

https://dzone.com/microservices-news-tutorials-tools

https://dzone.com/articles/design-patterns-for-microservice-communication

http://goinbigdata.com/how-to-create-health-check-for-restful-microservice-in-golang/

https://hackernoon.com/monitoring-containerized-microservices-with-a-centralized-logging-architecture-ba6771c1971a

https://github.com/maxyermayank/docker-compose-elasticsearch-kibana/blob/master/docker-compose.yml

https://elk-docker.readthedocs.io/

https://medium.com/@sece.cosmin/docker-logs-with-elastic-stack-elk-filebeat-50e2b20a27c6

https://logz.io/blog/metricbeat-tutorial/

https://github.com/cosminseceleanu/tutorials

Kubernetes
----------
https://linuxhint.com/install-minikube-ubuntu/

https://medium.com/@claudiopro/getting-started-with-kubernetes-via-minikube-ada8c7a29620

Command to Delete all deployments: kubectl delete --namespace default --all deployments

https://www.mirantis.com/blog/multi-container-pods-and-container-communication-in-kubernetes/

https://stackoverflow.com/questions/47173463/how-to-access-local-kubernetes-minikube-dashboard-remotely

https://docs.ansible.com/ansible/latest/modules/k8s_module.html

https://blog.logrocket.com/comparing-kubernetes-across-cloud-providers-gcp-aws-azure-f7653730cd09

https://hackernoon.com/deployment-of-full-scale-elk-stack-to-kubernetes-6f38f6c57c55

https://crondev.com/elk-stack-kubernetes/

https://github.com/instrumenta/kubeval

https://github.com/pires/kubernetes-elasticsearch-cluster

https://engineering.udacity.com/high-performance-elk-with-kubernetes-part-1-1d09f41a4ce2

https://www.learnitguide.net/2019/01/install-kubernetes-cluster-using-ansible.html

https://ahmet.im/blog/mastering-kubeconfig/

https://docs.fluentd.org/v0.12/articles/kubernetes-fluentd

Containers
----------
 - command to run a container by mounting the current directory as a volume ==> docker run -it -v ${PWD}:/tmp vishwanathj/vish-ansible:16.04 bash

- Docker inside docker ==> https://itnext.io/docker-in-docker-521958d34efd E.g; docker run -it -v ~/.ssh:/root/.ssh -v /var/run/docker.sock:/var/run/docker.sock container_image bash
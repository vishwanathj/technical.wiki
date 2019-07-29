Microservices
-------------
https://dzone.com/articles/design-patterns-for-microservices

https://dzone.com/microservices-news-tutorials-tools

https://dzone.com/articles/design-patterns-for-microservice-communication

https://dzone.com/articles/microservices-in-practice-1

http://goinbigdata.com/how-to-create-health-check-for-restful-microservice-in-golang/

https://www.nginx.com/blog/service-discovery-in-a-microservices-architecture/

https://ewanvalentine.io/microservices-in-golang-part-1/

https://specify.io/concepts/microservices

https://thesai.org/Downloads/Volume9No8/Paper_4-Comparison_of_Event_Choreography.pdf

https://softwareengineering.stackexchange.com/questions/372795/in-microservice-is-it-single-database-or-single-database-instance-for-each-serv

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

https://www.ianlewis.org/en/using-kubernetes-health-checks

https://carlos.mendible.com/2018/03/20/secure-your-kubernetes-services-with-nginx-ingress-controller-tls-and-more/

https://leadwithoutatitle.wordpress.com/2018/03/05/how-to-deploy-mongodb-with-persistent-volume-in-kubernetes/

https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.15/

https://blog.sourcerer.io/a-kubernetes-quick-start-for-people-who-know-just-enough-about-docker-to-get-by-71c5933b4633

https://github.com/kubernetes/community/tree/master/contributors/design-proposals

https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md

https://medium.com/@wso2tech/configure-local-kubectl-to-access-remote-kubernetes-cluster-ee78feff2d6d

https://www.digitalocean.com/community/tutorials/how-to-create-a-kubernetes-cluster-using-kubeadm-on-ubuntu-18-04

https://medium.com/@salqadri/build-your-own-multi-node-kubernetes-cluster-with-monitoring-346a7e2ef6e2

https://www.profiq.com/kubernetes-cluster-setup-using-virtual-machines/

https://blog.laputa.io/kubernetes-flannel-networking-6a1cb1f8ec7c

https://www.nakivo.com/blog/install-kubernetes-ubuntu/

https://medium.com/kubernetes-tutorials/kubernetes-dns-for-services-and-pods-664804211501

kubernetes sample commands:
- kubectl get pod <pod_name> -o yaml

Containers
----------
 - command to run a container by mounting the current directory as a volume ==> docker run -it -v ${PWD}:/tmp vishwanathj/vish-ansible:16.04 bash

- Docker inside docker ==> 

  A) https://itnext.io/docker-in-docker-521958d34efd E.g; docker run -it -v ~/.ssh:/root/.ssh -v /var/run/docker.sock:/var/run/docker.sock container_image bash

  B) from Mac to Ubuntu container: E.gl docker run -it -v ~/.ssh:/root/.ssh -v /var/run/docker.sock:/var/run/docker.sock -v /usr/local/bin/docker:/usr/bin/docker container_image bash

- A method to copy docker images --> https://stackoverflow.com/questions/23935141/how-to-copy-docker-images-from-one-host-to-another-without-using-a-repository

- http://unitstep.net/blog/2015/12/21/accessing-the-host-filesystem-from-a-docker-container-on-os-x-or-windows/
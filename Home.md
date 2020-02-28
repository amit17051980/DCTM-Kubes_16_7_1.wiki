Table of Contents
=================

[Testing Environment Details 2](#testing-environment-details)

[Step by Step Guide 2](#step-by-step-guide)

[Install docker 2](#install-docker)

[Install Minikube (Standalone Kubernetes)
2](#install-minikube-standalone-kubernetes)

[Install Helm and Tiller (Version 2.16)
2](#install-helm-and-tiller-version-2.16)

[Prepare Documentum Docker Images 3](#prepare-documentum-docker-images)

[Software 3](#_Toc32075754)

[Document 3](#_Toc32075755)

[References 3](#references)

How to Install Documentum in Kubernetes Environment

Testing Environment Details
===========================

  Category                  Details
  ------------------------- -----------------------------------
  Operating System          MacOS Catalina 10.15.3 (19D76)
  RAM                       16 GB
  CPU                       2.2 GHz 6-Core Intel Core i7
  Docker                    19.03.5, build 633a0ea
  Kubernetes (Standalone)   Minikube v1.6.1 on Darwin 10.15.3
  Helm + Tiller             Version:\"2.16.1\"
                            

Step by Step Guide
==================

Install docker
--------------

Please follow installation guide below to install docker for MacOS. The
package manager ***brew*** could be used, but it is recommended to
follow the docker documentations in general for this test exercise.

<https://docs.docker.com/docker-for-mac/install/>

Install Minikube (Standalone Kubernetes)
----------------------------------------

Please follow installation guide below to install Kubernetes (Minikube)
on MacOS. This is not how this being setup on enterprise environment,
but this help explore the Kubernetes in the Developer's machine.

<https://kubernetes.io/docs/tasks/tools/install-minikube/#minikube-before-you-begin-1>

<https://kubernetes.io/docs/tasks/tools/install-minikube/#tab-with-md-1>

Install Helm and Tiller (Version 2.16)
--------------------------------------

The current versions of the Helm Charts provided by OpenText doesn't
work under Helm3. Tiller has been removed on Helm3 to address some
security concerns in Kubernetes ecosystems. The instructions provided by
OpenText are associated with Client-Server Helm architecture and cannot
be used against Helm3.

As of today, the only commands you need to run are as below.

Prepare Documentum Docker Images
--------------------------------

Download Documentum Content Server docker image from the OpenText
support site.

[]{#_Toc32075754 .anchor}Software:

<https://mimage.opentext.com/support/ecm/secure/software/dell/documentum/documentumcontentserver/16.7.1/contentserver_16.7.1000_docker_centos.tar>

[]{#_Toc32075755 .anchor}Document:

<https://knowledge.opentext.com/knowledge/llisapi.dll/Open/77242433>

mkdir -p CS\_16\_7\_1000

cd CS\_16\_7\_1000

tar -xvf ../contentserver\_16.7.1000\_docker\_centos.tar

tar -xvf HelmChart.tar

tar -xvf Scripts.tar

tar -xvf cs-secrets-16.7.1000-0847.tgz

docker pull graylog/graylog:3.1.4

docker load -i contentserver\_centos\_16.7.1000.0847.tar

helm install \--name cs-secrets
/Users/amitgupta/Downloads/CS\_16\_7\_1000/cs-secrets
\--tiller-namespace kube-system \--namespace kube-system

References
==========

Helm & Tiller (Client Server Installation)

<https://rancher.com/docs/rancher/v2.x/en/installation/options/helm2/helm-init/>

HelmChart (Version:2)

helm install \--name my-postgres \\

\--set postgresqlPassword=password,postgresqlDatabase=my-database \\

stable/postgresql

export POSTGRES\_PASSWORD=\$(kubectl get secret \--namespace default
postgresql-1580500301 -o jsonpath=\"{.data.postgresql-password}\" \|
base64 \--decode)

kubectl run postgresql-1580500301-client \--rm \--tty -i
\--restart=\'Never\' \--namespace default \--image
docker.io/bitnami/postgresql:11.6.0-debian-10-r5
\--env=\"PGPASSWORD=\$POSTGRES\_PASSWORD\" \--command \-- psql \--host
postgresql-1580500301 -U postgres -d my-database -p 5432

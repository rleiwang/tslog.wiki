Welcome to the tslog wiki!

### setup minikube and helm on Mac
1. Install [Docker Desktop for Mac](https://hub.docker.com/editions/community/docker-ce-desktop-mac)
2. Install minikube

   `brew install minikube`
3. replace kubectl from minikube (Docker Desktop installed kubectl)

   `brew link -overwrite kubectl`
4. install [Hyperkit driver](https://github.com/kubernetes/minikube/blob/master/docs/drivers.md#hyperkit-driver)
5. set Hyperkit as default

   `minikube config set vm-driver hyperkit`
6. start minikube cluster

   `minikube start`
7. initialize docker env. (Note: docker images will show images visible to minikube, the view is different from docker daemon itself)

   `eval $(minikube docker-env)`
8. enable minikube ingress

   `minikube addons enable ingress`
9. install Helm

   `brew install helm`
10. install Tiller. (note: it is required every time after minikube start)

    `helm init`
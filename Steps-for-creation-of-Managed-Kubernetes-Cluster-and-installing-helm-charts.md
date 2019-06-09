* 1.Login to digital ocean https://cloud.digitalocean.com/
* 2.Navigate to Manage--> Kubernetes --> Create a Kubernetes cluster.
* 3.Choose Data center region, cluster capacity add tages if necessary and input a name for the cluster and hit on create
* 4.While the cluster is getting created hit on get started and setup kubectl in the local machine and skip the doctl part in the install management tools
* 5.Download the config file and place it in the .kube directory.
* 6.Naviagte to the .kube directory from the command prompt to connect to kubernetes manually.
* 7.After routing to the .kube direcotry paste this command |||kubectl --kubeconfig="elasticstack-kubeconfig.yaml" get nodes||| in the command prompt and hit enter.
* 8.We get to see the list of nodes in the command prompt that we created while provisioning the cluster in digital ocean.
* 9.Copy the contents from the downloaded config file to the config in .kube directory.
* 10.Create a Kubernetes name space by using the command |||kubectl apply -f yourfilename.yaml|||
* 11.Get the current context by using command |||kubectl config current-context|||
* 12.Now update the kubeconfig with the namespace we created by using the command |||kubectl config set-context theithollow --namespace=hollow-namespace --cluster=name in downloaded config file --user= user in config file||| in donwloaded config file.
* 13.Change the context to use the name space we created  by using the command |||kubectl config use-context theithollow|||
* 14.View the current context by using the command |||kubectl config current-context|||
* 15.For windows users setup chocolate package manager by visiting this link |||https://chocolatey.org/install#install-with-powershellexe|||and then download and install helm package.
* 16.Now download the helm package to install and initialize helm
* 17.Now open the power shell and install helm classic(cluster-adminent side) by using the command |||choco install kubernetes-helm|||.
* 18.As the context is setup now we can isntall the Tiller(Server side component of the Helm) by hitting the command |||helm init --history-max 200|||
* 19.Now we need to add the Kubernetes credentials with the following commands:
* ||||-->kubectl create serviceaccount --namespace kube-system tiller
* -->kubectl create clusterrolebinding tiller-cluster-rule \
*    --clusterrole=cluster-admin --serviceaccount=kube-system:tiller
* -->kubectl patch deploy --namespace kube-system tiller-deploy \
*    -p '{"spec":{"template":{"spec":{"serviceAccount":"tiller"}}}}'|||
* 20.With the service account permissions being seyup we can now upgrade the Tiller component by using the command |||helm init --upgrade|||
* 21.Now to install an application with Helm we hit the command |||helm search||| and we get the list of the charts available iwth the release versions.
* 22.Before installing the charts we just hit the command |||helm repo update||| to update the repo.
* 23.Now we perform the acutal installation of the application by usning the command|||helm install stable/elasticsearch||| and the output says that elasticsearch clsuter has been installed.
* 24.From outside the cluster run the following commands to access the elasticsearch locally:
* |||**export POD_NAME=$(kubectl get pods --namespace hollow-namespace -l "app=elasticsearch,component=client,release=exegetical-beetle" -o jsonpath="{.items[0].metadata.name}")		
* **echo "Visit http://127.0.0.1:9200 to use Elasticsearch"
* **kubectl port-forward --namespace hollow-namespace $POD_NAME 9200:9200|||

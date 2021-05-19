### Installation 

This documentation will refer to our installation process of Dask Gateway + JupyterHub on a Kubernetes backend, in particular
using the `daskhub` helm chart. The official `daskhub` installation instructions are [here](https://docs.dask.org/en/latest/setup/kubernetes-helm.html).

Helm and other pre-requisites have to be followed from the official documentation. The file `values.yaml` contains our 
desired configuration.
```
helm upgrade --wait --install --render-subchart-notes dhub dask/daskhub --values=values.yaml
```

### Explanations for relevant sections in our `values.yaml` configuration 

#### Tokens
The tokens are generated using:  
```
openssl rand -hex 32
```

#### JupyterHub

* Users and administrators for JupyterHub are added to the configuration file, until there is a
more advanced option (e.g. OAuth).
* We can define the default and a list of alternative images. More details on images in the Daskhub image section
* CVMFS can be installed on the cluster following [these instructions](https://github.com/PanDAWMS/prp-osg-cvmfs) and then mounted to the Jupyter pods

#### Dask gateway
* Traefik service: note the service for dask-gateway is marked as LoadBalancer. This is to be able to connect to Dask Gateway directly from outside the K8s cluster.

* We have added CVMFS to the workers in the Dask cluster as well, although I believe it might be required in the Jupyter pod only.

* optionHandler: by default Dask Gateway does not allow users to overwrite worker size (CPU, memory)  or image configuration. This has to be enabled explicitly.
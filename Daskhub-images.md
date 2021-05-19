### Client and worker environment

Client environment (e.g. the Jupyter notebook or your python client) and the Dask Worker environment need to match. If you are using any particular package, compatible versions of it need to be installed on both sides. In the case of a LOCAL cluster client and workers run locally on the same environment and you don't need to pay attention on matching environments. 

We are building on top of the default images available for Daskhub. 

| Jupyter image | Conda environment | Worker image | Description |
| ------------- | ------------- | ----- | ----- |
| [pangeo/base-notebook:2020.11.06](https://github.com/pangeo-data/pangeo-docker-images) | notebook | [daskgateway/dask-gateway:0.9.0](https://github.com/dask/dask-gateway/tree/main/dask-gateway) | Basic Dask installation. We have overwritten this option with our images |

| [pangeo/base-notebook:2020.11.06](https://github.com/gcp4hep/analysis-cluster/tree/main/daskhub/docker/jupyter-coffea) | notebook | [daskgateway/dask-gateway:0.9.0](https://github.com/gcp4hep/analysis-cluster/tree/main/daskhub/docker/daskgateway-coffea) | Basic Dask installation. We have overwritten this option with our images |

| [pangeo/base-notebook:2020.11.06](https://github.com/pangeo-data/pangeo-docker-images) | notebook | [daskgateway/dask-gateway:0.9.0](https://github.com/dask/dask-gateway/tree/main/dask-gateway) | Basic Dask installation. We have overwritten this option with our images |




https://github.com/nsmith-/dask-hep-tutorial
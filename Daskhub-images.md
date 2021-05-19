### Client and worker environment

Client environment (e.g. the Jupyter notebook or your python client) and the Dask Worker environment need to match. If you are using any particular package, compatible versions of it need to be installed on both sides. In the case of a LOCAL cluster client and workers run locally on the same environment and you don't need to pay attention on matching environments. 

We are building on top of the default images available for Daskhub. 

| Jupyter image | Conda environment | Worker image | Description |
| ------------- | ------------- | ----- | ----- |
| [pangeo/base-notebook:2020.11.06](https://github.com/pangeo-data/pangeo-docker-images) | notebook | [daskgateway/dask-gateway:0.9.0](https://github.com/dask/dask-gateway/tree/main/dask-gateway) | Basic Dask installation. We have overwritten this option with our images |
| [eu.gcr.io/gke-dev-311213/jupyter-coffea:20210518](https://github.com/gcp4hep/analysis-cluster/tree/main/daskhub/docker/jupyter-coffea) | notebook | [eu.gcr.io/gke-dev-311213/dask-gateway-coffea:20210518](https://github.com/gcp4hep/analysis-cluster/tree/main/daskhub/docker/daskgateway-coffea) | This image is based on the dependencies used [in this PyHEP tutorial](https://github.com/nsmith-/dask-hep-tutorial). It includes coffea, python-graphviz, mimesis on top of the default pangeo image. |
| [eu.gcr.io/gke-dev-311213/jupyter-ml:20210518](https://github.com/gcp4hep/analysis-cluster/tree/main/daskhub/docker/jupyter-ml) | notebook | [eu.gcr.io/gke-dev-311213/dask-gateway-ml:20210518](https://github.com/gcp4hep/analysis-cluster/tree/main/daskhub/docker/daskgateway-ml) |  Image based on Fang-Ying's request which includes root, keras, flatbuffers, joblib, pillow, pytz, scikit-learn, scipy, energyflow, root-numpy, sklearn, awkward, uproot on top of the default pangeo image.|

This is a selection of images to kickstart the activity and we need to gain some experience with the dependencies and also image generation. Adding new dependencies (in particular with Conda!!!) and uploading it to the image repository requires a lot of patience, so requests for new images need to be streamlined.

Currently we are uploading images to the European GCP image repository (`eu.gcr.io`/`gke-dev-311213`/`image`:`tag`), so that the images are close to the compute cluster. The process to upload images to GCP image repository is the same as to any other repository, but you will have to install `gcloud` SDK and configure your docker configuration using https://cloud.google.com/sdk/gcloud/reference/auth/configure-docker.

When starting JupyterHub, you will be given the choice of image:
![Image selection](https://raw.githubusercontent.com/gcp4hep/analysis-cluster/main/daskhub/media/jh_image_selection.png)

CVMFS is installed on the Kubernetes cluster and mounted both to the Jupyter notebooks and Dask worker pods (not sure if the latter is required). This allows you to interact with ATLAS tools from the Jupyter command line. 

> :information_desk_person: Some more testing of the CVMFS setup and configuration of all tools is required.

### Setting up ATLAS environment from Jupyter
The basic ATLAS setup (similarly to how it's done on lxplus) is done through:
```
>> echo $ATLAS_LOCAL_ROOT_BASE/
/cvmfs/atlas.cern.ch/repo/ATLASLocalRootBase/
>> source ${ATLAS_LOCAL_ROOT_BASE}/user/atlasLocalSetup.sh
```
Then you can setup further tools, for example you could setup Rucio to get a list of file replicas. However such interaction will require that you upload a valid proxy to your notebook.

![setting up ATLAS environment](https://github.com/gcp4hep/analysis-cluster/blob/main/daskhub/media/cvmfs_rucio.png)

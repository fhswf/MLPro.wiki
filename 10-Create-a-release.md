Creation of a new release requires the following steps:

### 1 Preparation
* Inform all developers to stop merging code to main
* Rename label 'next release' to 'vX.Y.Z'
* Create new label 'next release'
* Relabel all open issues with label 'vX.Y.Z' to 'next label'
  
### 2 Main Steps
* Update version in file ./setup.py
* Update version in file ./src/mlpro/setup.py
* Update version in file ./src/conda/meta.yaml
* Update version in file ./doc/rtd/conf.py
* Create a new release and related tag 'vX.Y.Z'
* Auto-generate and complete the release notes
* Release
* Check repository actions 

### 3 Postprocessing
* 
* Inform all developers about the new release

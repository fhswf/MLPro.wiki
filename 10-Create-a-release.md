Creation of a new release requires the following steps:

### 1 Preparation
* Create a new [GitHub Issue](https://github.com/fhswf/MLPro/issues/new?assignees=detlefarend&labels=admin&projects=&template=release-checklist.md&title=Release+vX.Y.Z) for the releasing and tick off all steps
* Inform all developers to stop merging code to main
* Rename label 'next release' to 'vX.Y.Z'
* Create new label 'next release'
* Relabel all open issues with label 'vX.Y.Z' to 'next label'
* Check issues labelled with 'vX.Y.Z' for plausibility
  
### 2 Main Steps
* Update version in file ./setup.py
* Update version in file ./src/mlpro/setup.py
* Update version in file ./src/conda/meta.yaml
* Update version in file ./doc/rtd/conf.py
* Create a new release and related tag 'vX.Y.Z'
* Auto-generate and complete the release notes
* Do the release
* Check repository actions 
* Activate the new release in ReadTheDocs (as user mlpro-admin)

### 3 Postprocessing
* Check [Online Documentation](https://mlpro.readthedocs.io/)
* Check [MLPro in PyPI](https://pypi.org/project/mlpro/)
* Check [MLPro in Anaconda](https://anaconda.org/mlpro/mlpro/)
* Update all open branches from main
* Inform all developers about the new release

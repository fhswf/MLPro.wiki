The **MLPro Extension Hub (MEH)** is a part of the online documentation introduced with release 1.2.0. It contains all whitelisted external MLPro extensions that meet well defined [criteria](https://mlpro.readthedocs.io/en/latest/content/04_extensions/sub/01_intro.html). A daily running workflow scans all potential extensions on GitHub and creates an issue for those that are not yet whitelisted or blacklisted. This issue is assigned to all MLPro administrators. Furthermore, all contributors of the extension will be informed by a comment within this issue (example: [#855](https://github.com/fhswf/MLPro/issues/855)).

The MEH consists of the following components:
- [Section "Extension Hub" of the online documentation](https://mlpro.readthedocs.io/en/latest/content/04_extensions/main.html)
- [Workflow "Update Extension Hub"](https://github.com/fhswf/MLPro/actions/workflows/extension_hub.yml) (runs daily and can also be executed manually on demand)
- [Folder ./extensions](https://github.com/fhswf/MLPro/tree/main/extensions) 
    - [Whitelist](https://github.com/fhswf/MLPro/blob/main/extensions/whitelist)
    - [Blacklist](https://github.com/fhswf/MLPro/blob/main/extensions/blacklist)
    - [Subfolder ./templates](https://github.com/fhswf/MLPro/tree/main/extensions/templates)
    - [Python script update_extension_hub.py](https://github.com/fhswf/MLPro/blob/main/extensions/update_extension_hub.py)


**How to whitelist a new extension**


**Reasons for blacklisting an extension**






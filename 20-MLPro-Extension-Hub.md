The **MLPro Extension Hub (MEH)** is a part of the online documentation introduced with release 1.2.0. It contains all whitelisted external MLPro extensions that meet well defined [requirements](https://mlpro.readthedocs.io/en/latest/content/04_extensions/sub/01_intro.html). A daily running workflow scans all potential extensions on GitHub and creates an issue for those that are not yet whitelisted or blacklisted. This issue is automatically assigned to all MLPro administrators. Furthermore, all contributors of the extension will be informed by being mentioned explicitly in a comment within this issue (example: [#855](https://github.com/fhswf/MLPro/issues/855)).

**The MEH consists of the following components:**
- [Section "Extension Hub" of the online documentation](https://mlpro.readthedocs.io/en/latest/content/04_extensions/main.html)
- [Workflow "Update Extension Hub"](https://github.com/fhswf/MLPro/actions/workflows/extension_hub.yml) (runs daily and can also be executed manually on demand)
- [Folder ./extensions](https://github.com/fhswf/MLPro/tree/main/extensions) 
    - [Whitelist](https://github.com/fhswf/MLPro/blob/main/extensions/whitelist)
    - [Blacklist](https://github.com/fhswf/MLPro/blob/main/extensions/blacklist)
    - [Subfolder ./templates](https://github.com/fhswf/MLPro/tree/main/extensions/templates)
    - [Python script update_extension_hub.py](https://github.com/fhswf/MLPro/blob/main/extensions/update_extension_hub.py)


### 1 How to whitelist a new extension
1. Check the [requirements](https://mlpro.readthedocs.io/en/latest/content/04_extensions/sub/01_intro.html)
2. Add a new line with the full technical name of the repository to the [Whitelist](https://github.com/fhswf/MLPro/blob/main/extensions/whitelist)
3. Update and close the related issue


### 2 How to blacklist a new extension
1. Add a new line with the full technical name of the repository to the [Blacklist](https://github.com/fhswf/MLPro/blob/main/extensions/blacklist)
2. Justify the decision in the related related issue and close it


### 3 Reasons for blacklisting an extension
"Spam repositories" (e.g. auto-generated mass repositories) with nonsensical content are to be blacklisted. Furthermore, an extension is blacklisted that does not meet the minimum requirements or is met with justified rejection in the community. The authors of such an extension should be informed about the reasons for the blacklisting.


### 4 Step-by-step process of creating a new MLPro extension for the MLPro team
This documentation outlines a comprehensive step-by-step guide for creating a new MLPro extension to augment the functionalities of the MLPro platform.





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
This documentation outlines a comprehensive step-by-step guide for creating a new MLPro extension to augment the functionalities of the MLPro library.
1. To begin, open GitHub and log in using the "mlpro-admin" credentials.
2. Access the [MLPro extension template](https://github.com/fhswf/MLPro-extension) and create a new repository from it.

   ![image](https://github.com/fhswf/MLPro/assets/88610818/ec21f253-2bea-40d8-9225-e3a7bb57d29e)

3. Specify the repository name (MLPro-Int-XXXX), description (MLPro: Integration XXXX), and select the visibility (public, internal, or private), then proceed to create the repository.

   ![image](https://github.com/fhswf/MLPro/assets/88610818/ebda0af4-1f1e-4b1e-b696-caa011959ad5)

4. Once the repository is created, generate a new token to enable unit test functionality.

   ![image](https://github.com/fhswf/MLPro/assets/88610818/54dfc1eb-e141-4df8-8ad6-0adc59363557)

   ![image](https://github.com/fhswf/MLPro/assets/88610818/b16f595a-f68f-4c1e-96c2-e71d74b8b4ef)

   ![image](https://github.com/fhswf/MLPro/assets/88610818/b7c15745-3d97-4e64-a260-633090d1ce51)

   ![image](https://github.com/fhswf/MLPro/assets/88610818/cfef5730-9484-42f2-bd75-5c2e2660a281)

5. Add a unique note for the token (MLPro-Int-XXXX CI/Unit Test), set the expiration to "No expiration," and enable the "repo" scope to allow full control of private repositories. Finally, click "Generate token" to create the token.

   ![image](https://github.com/fhswf/MLPro/assets/88610818/562896fd-d2c3-43aa-8145-a70aec18c44a)

   ![image](https://github.com/fhswf/MLPro/assets/88610818/97e091e2-a9e9-4b2c-8476-841791c58180)

6. Once generated, the token will appear on your screen. Please note that it will only be visible once. Make sure to copy and paste it somewhere for temporary storage.

   ![image](https://github.com/fhswf/MLPro/assets/88610818/5e050251-2fb7-4ab3-b1af-9ea07fe0e043)

   ![image](https://github.com/fhswf/MLPro/assets/88610818/72a16f2d-5d39-4639-9192-ce5c51506485)

7. You can now add the token to the unit test's actions secret key for further integration. Please proceed to add it as a new secret key named "CI_UNIT_TEST" for the repository. Upon successful addition, the new secret will appear on your screen.

   ![image](https://github.com/fhswf/MLPro/assets/88610818/a02fea68-5c4a-4603-a04c-633360a736bb)

   ![image](https://github.com/fhswf/MLPro/assets/88610818/937b90b5-be1f-454b-a7c6-0c6e4b77badb)

   ![image](https://github.com/fhswf/MLPro/assets/88610818/ede0c55f-6b03-44fe-8ec0-f65f67dedb19)

   ![image](https://github.com/fhswf/MLPro/assets/88610818/81e29647-bcc2-40f4-ac34-e3e2eeea19fc)

8. Next, proceed to log in to the [Read the Docs portal](https://readthedocs.org/accounts/login/?next=/dashboard/).

   ![image](https://github.com/fhswf/MLPro/assets/88610818/8687cd18-663d-4fdc-8d1e-c51082887286)

9. Import your project by selecting your repository from the list of projects. Note that it might take some time for your new repository to appear in the list, so be patient and refresh the page as needed until you locate your repository. Once found, click the "+" button to initiate the import process.

   ![image](https://github.com/fhswf/MLPro/assets/88610818/6590a402-a659-454f-8d31-04741e33ed0c)

   ![image](https://github.com/fhswf/MLPro/assets/88610818/f6eebef9-76ea-43b1-bac0-c18307cc061f)

   ![image](https://github.com/fhswf/MLPro/assets/88610818/c9e01942-36d2-48c6-8a2e-7ed202297928)

   ![image](https://github.com/fhswf/MLPro/assets/88610818/e0f76fca-5cdd-44a8-b456-b73beda326b6)

1. Build your version and wait until it is fully built. Then, try opening the documentation from the provided URLs. If the documentation opens successfully, it indicates that your documentation has been built successfully and is accessible to the public.

   ![image](https://github.com/fhswf/MLPro/assets/88610818/9365d0f1-be8e-4aec-a615-ad7d3bdc88e9)

   ![image](https://github.com/fhswf/MLPro/assets/88610818/3b34bf9f-1659-423d-bc21-7370699eb050)

1. Return to your GitHub repository and navigate to the settings. Then, add the URL of the documentation to the website section and include relevant topics to categorize the repository effectively.

   ![image](https://github.com/fhswf/MLPro/assets/88610818/213c6629-0a21-4847-a948-5168d7feee33)

   ![image](https://github.com/fhswf/MLPro/assets/88610818/f81dba72-f9d4-4363-8e25-f85f210eda19)

1. Your repository is now fully configured and ready for use.















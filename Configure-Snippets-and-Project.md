
The configurations for snippets and your project are store in a file called `phs-config.yaml` which is constantly used by Phenospy. In this file, you specify which ontologies should be used for creating snippets and project metadata.

Start your descriptions by configuring this file. You may modify the [precooked phs-config.yaml file](https://github.com/sergeitarasov/PhenoScript/tree/main/phenospy_package/phenospy/package-data) according to your requirements.

# Setup  `phs-config.yaml` 

- Open `phs-config.yaml`and indicate the following information:

    - Path to the snippets folder that is used by the VS Code Phenoscript extension. You can find help in the file.

    - Authors of the project

    - A short title for the project

- Next, indicate which ontologies you would like to import terms from by using an absolute path to the local directory or URL.

- Specify the namespaces for the terms to be imported. Only terms for the specified namapaces will be imported. 

When the file YAML has been configured, make the snippets for VS Code Phenoscript extension by using Phenospy (see the code below). Snippets will be automatically copied into the extension directory specified in the YAML file. 

*Note: Phenoscript already includes precooked snippets to describe insect phenotypes by default, so you may skip this step of creating the snippets.*


# Make snippets using Phenospy

```py

from phenospy import *

yaml_file = 'path to phs-config.yaml'
make_vscodeSnips(yaml_file)

```


# Using snippets in Phenoscript VS Code extension

Once you begin typing the first letters of an ontological entity, VS Code will automatically show you the math terms that were imported as snippets from the designated ontologies.  It is only necessary to select the appropriate term.

Moreover, Phenoscript extension provides some built-in snippets that can be used to write code more quickly:

- Upon typing `tmp`, you will find some code snippets for certain types of traits that require complex semantic statements.

- If you type `id-tag` and click enter, a unique personalized tag will be created to be used in the descriptions.
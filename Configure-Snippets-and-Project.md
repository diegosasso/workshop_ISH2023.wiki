
The configurations for snippets and your project are stored in a file called `phs-config.yaml` which is constantly used by Phenospy. In this file, you specify which ontologies should be used for creating snippets and project metadata.

Start your descriptions by configuring this file. You may modify the [pre-cooked phs-config.yaml file](https://github.com/sergeitarasov/PhenoScript/blob/main/phenospy_package/phenospy/package-data/phs-config.yaml) according to your requirements.

# Setup  `phs-config.yaml` 

- Open `phs-config.yaml` and change the following information:

1. Path to the snippets folder that is used by the VS Code Phenoscript extension.

First, locate the section indicated below. 

```yaml
# ADD CORRECT DIRECTORY
snippet-dir: /.../.vscode/extensions/tarasov-lab.phenoscript-0.0.12/snippets/
```

Then change to the correct path depending on your own computer. On Windows (your_user_name will depend on your personal information):

```yaml
# ADD CORRECT DIRECTORY
snippet-dir: C:\Users\your_user_name\.vscode\extensions\tarasov-lab.phenoscript-0.0.16\snippets\
```

On macOS (your_user_name will depend on your personal information):

```yaml
# ADD CORRECT DIRECTORY
snippet-dir: /Users/your_user_name/.vscode/extensions/tarasov-lab.phenoscript-0.0.16/snippets/
```

2. Authors of the project. Locate the section indicated below and change it to your own personal information. Add as many authors as desired. 

```yaml
authors:
  'First1 Last1': https://orcid.org/0000-0001-xxxx-xxxx
  'First2 Last2': https://orcid.org/0000-0001-xxxx-xxxx
```

For example:

```yaml
authors:
  'Diego Porto': https://orcid.org/0000-0002-1657-9606
  'Sergei Tarasov': https://orcid.org/0000-0001-5237-2330
  'Istvan Miko': https://orcid.org/0000-0001-9719-0215
```

3. A short title for the project. Locate the section indicated below and change it to your own title.

```yaml
# ADD a short title for your project
project-title: "My New species"
```

For example:

```yaml
# ADD a short title for your project
project-title: "Nice wasp species"
```

4. Next, indicate which ontologies you would like to import terms from by using an absolute path to the local directory or URL. Locate the section indicated below and change it in your own file. Add or remove the `#` from the lines as desired.

```yaml
importOntologies:
  - https://raw.githubusercontent.com/insect-morphology/aism/master/aism.owl
  # - https://raw.githubusercontent.com/insect-morphology/colao/master/colao.owl
  - https://raw.githubusercontent.com/hymao/hao/master/hao.owl
  - https://raw.githubusercontent.com/pato-ontology/pato/master/pato.owl
  - https://raw.githubusercontent.com/obophenotype/biological-spatial-ontology/master/bspo.owl
  - https://raw.githubusercontent.com/evoinfo/cdao/master/cdao.owl
  - https://raw.githubusercontent.com/information-artifact-ontology/IAO/v2020-12-09/iao.owl
  - https://raw.githubusercontent.com/oborel/obo-relations/master/ro.owl
  - https://raw.githubusercontent.com/bio-ontology-research-group/unit-ontology/master/uo.owl
  - http://camwebb.info/dsw/dsw.owl
  # - https://raw.githubusercontent.com/sergeitarasov/taxonomy-repo/main/owl/taxonomy-repo.owl                                  
  - https://raw.githubusercontent.com/sergeitarasov/PhenoScript/main/phenospy_package/phenospy/package-data/phenoscript.owl     
  - https://raw.githubusercontent.com/BiodiversityOntologies/bco/master/bco.owl                                                 
  - http://purl.obolibrary.org/obo/uberon/uberon-base.owl                                                                       
```

5. Specify the namespaces for the terms to be imported. Only terms for the specified namapaces will be imported. Locate the section indicated below and change it in your own file. Add or remove the `#` from the lines as desired.

```yaml
namespace:
  default:    http://www.w3.org/2002/07/owl#
  others:
    rdfs:     http://www.w3.org/2000/01/rdf-schema#
    formats:  http://www.geneontology.org/formats/oboInOwl#
    dc:       http://purl.org/dc/
    hao:      http://purl.obolibrary.org/obo/HAO_
    aism:     http://purl.obolibrary.org/obo/AISM_
    # colao:    http://purl.obolibrary.org/obo/COLAO_
    bfo:      http://purl.obolibrary.org/obo/BFO_
    ro:       http://purl.obolibrary.org/obo/RO_
    obi:      http://purl.obolibrary.org/obo/OBI_
    ncbi:     http://purl.obolibrary.org/obo/NCBITaxon_
    iao:      http://purl.obolibrary.org/obo/IAO_
    bspo:     http://purl.obolibrary.org/obo/BSPO_
    pato:     http://purl.obolibrary.org/obo/PATO_
    pato2:    http://purl.obolibrary.org/obo/pato#
    caro:     http://purl.obolibrary.org/obo/CARO_
    cdao:     http://purl.obolibrary.org/obo/CDAO_
    unit:     http://purl.obolibrary.org/obo/UO_
    dsw:      http://purl.org/dsw/
    dwc:      http://rs.tdwg.org/dwc/terms/
    # zoo:      http://zoobank.org/
    gbif:     https://www.gbif.org/species/
    phs:      https://github.com/sergeitarasov/PhenoScript/PHS_
    # uberon:   http://purl.obolibrary.org/obo/UBERON_
    # obo: http://purl.obolibrary.org/obo/
```

When the file YAML has been configured, make the snippets for VS Code Phenoscript extension by using Phenospy (see the code below). Snippets will be automatically copied into the extension directory specified in the YAML file. 

*Note: Phenoscript already includes precooked snippets to describe insect phenotypes by default, so you may skip this step of creating the snippets.*


# Make snippets using Phenospy

1. In VS Code, go to "File", then "New File" and create a new file called `make_snippets.py`.
4. Copy-paste the code from below into the `make_snippets.py` file. 
5. If you have the Python extension installed in your VS Code, then just run the code by clicking on the "play" button ("Run Python file") at the top-right corner of the VS Code console.

```py

from phenospy import *

yaml_file = 'path to phs-config.yaml'
make_vscodeSnips(yaml_file)

```


# Using snippets in Phenoscript VS Code extension

Once you begin typing the first letters of an ontological entity, VS Code will automatically show you the math terms that were imported as snippets from the designated ontologies.  It is only necessary to select the appropriate term.

Moreover, the Phenoscript extension provides some built-in snippets that can be used to write code more quickly:

- Upon typing `tmp`, you will find some code snippets for certain types of traits that require complex semantic statements.

- If you type `id-tag` and click enter, a unique personalized tag will be created to be used in the descriptions.
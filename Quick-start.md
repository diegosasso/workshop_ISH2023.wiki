
<a href="https://www.gbif.org/species/9555912"><img src="https://raw.githubusercontent.com/sergeitarasov/PhenoScript/main/examples/img/H_sicardi.jpg" alt="Helictopleurus sicardi" title="Helictopleurus sicardi" width="300" /></a>

Let's describe some traits of a dung beetle from the figure above. It is a male phenotype of the species [_Helictopleurus sicardi_](https://www.gbif.org/species/9555912) (Coleoptera: Scarabaeinae)  that occurs in Madagascar.


We will describe the traits in Phenoscript language in VScode, followed by converting it into OWL format and annotated natural language description in Markdown format using the Phenospy package.

# Requirements

You need to have the [Phenoscipt VS Code extension](https://github.com/diegosasso/workshop_ISH2023/wiki/Configure-Phenoscript-VS-Code) and the [Phenospy package](https://github.com/diegosasso/workshop_ISH2023/wiki/Install-Phenospy) installed.

*Note that to start using Phenoscript, one must first configure snippets in the `phs-config.yaml` file. Phenoscript extension comes with pre-cooked snippets from the AISM and HAO 2.0 ontologies by default, which we will use in this tutorial (no separate configuration is required).*

# Phenoscript Description

1. Open your 'my_description.phs' file in VS Code.
2. Copy-paste the text below into 'my_description.phs'. Save the file again. Done!

  ```py
  OTU = {
    DATA = {
      uberon-male_organism:id-1 .rdfs-label 'Helictopleurus sicardi';
    }

    TRAITS = {
      uberon-male_organism:id-1 > aism-protibia >> pato-black;
      uberon-male_organism:id-1 > aism-pronotum >> pato-convex;
    }
  }
  ```

This simple Phenoscript description states that the male labeled 'Helictopleurus sicardi' has a black protibia and a convex pronotum.

Semantic descriptions can be thought of as graphs with nodes representing phenotype entities and edges representing relationships between them. Below is an example of how this graph can be visualized.

```mermaid
graph LR

    A(uberon-male_organism:id-1) -- .rdfs-label --> B(<font color=black>Helictopleurus sicardi)
    A(uberon-male_organism:id-1) -- .has_part --> C(aism-protibia)
    A(uberon-male_organism:id-1) -- .has_part --> C1(aism-pronotum)
    C -- .bearer_of -->  D(pato-black)
    C1 -- .bearer_of -->  D1(pato-convex)

    linkStyle default stroke:#0077be
    linkStyle 0 stroke:orange
    style B fill:orange   ;

```

Note that Phenoscript has the following syntax features. The symbol `:` represents a personalized tag that is any alphanumeric ID (i.e., `id-1`); this indicates that a node is the same across different lines of the code. This tag prevents us from having three different individuals (nodes) referring to `uberon-male_organism`. Furthermore, the symbols `>` and `>>` are aliases that serve as shortcuts to indicate `has part` and `bearer of` relationships respectively.

[Introduction to Phenoscript](https://github.com/diegosasso/workshop_ISH2023/wiki/Introduction-to-Phenoscript-Language) provides detailed descriptions of the language's rules.

# The following part is optional

## Converting Phenoscript to OWL and Markdown 

1. In your `workshop_ish2023` folder, create two subfolders `output` and `md`.
2. Make sure the `phs-config.yaml` file is configured as explained [here](https://github.com/diegosasso/workshop_ISH2023/wiki/Configure-Snippets-and-Project). The file `phs-config.yaml` contains all the necessary information for converting the Phenoscript file format PHS into OWL.
3. In VS Code, go to "File", then "New File" and create a new file called `my_script.py`.
4. Copy-paste the code from below into the `my_script.py` file. This code reads in the Phenoscript `phs` file, transforms it into XML and OWL formats (the files are stored in the output folder), and then converts the OWL file into annotated natural language description (the file is saved in the md folder).
5. If you have the Python extension installed in your VS Code, then just run the code by clicking on the "play" button ("Run Python file") at the top-right corner of the VS Code console.
  ```py

  from phenospy import *
  import os

  # Get the current directory
  current_dir = os.getcwd()

  # -----------------------------------------
  # ARGUMENTS
  # -----------------------------------------
  phs_file    = os.path.join(current_dir, 'my_description.phs')
  yaml_file   = os.path.join(current_dir, 'phs-config.yaml')
  save_dir    = os.path.join(current_dir, 'output/')
  save_pref   = 'H_sicardi'

  # -----------------------------------------
  # Convert PHS to OWL and XML
  # -----------------------------------------
  phsToOWL(phs_file, yaml_file, save_dir, save_pref)

  # -----------------------------------------
  # OWL to Markdown
  # -----------------------------------------
  # get owl file
  owl_file = os.path.join(save_dir, save_pref + '.owl')

  # Make NL graph
  onto = owlToNLgraph(owl_file)

  # Convert NL graph to Markdown
  taxon = 'Helictopleurus sicardi'
  file_md = os.path.join(current_dir, 'md', 'H_sicardi.md')
  ind0 = onto.search(label = taxon)[0]
  NLgraphToMarkdown(onto, ind0, file_save = file_md, verbose =False)

  ```

5. Open the Markdown file `H_sicardi.md` from the `md` folder in VScode and click Ctrl+Shift+V (Ctrl+Shift+V on macOS). The Markdown will be rendered into a formatted document that looks like this:

<!-- Helictopleurus sicardi -->
- [male organism](http://purl.obolibrary.org/obo/UBERON_0003101), [protibia](http://purl.obolibrary.org/obo/AISM_0000067): [black](http://purl.obolibrary.org/obo/PATO_0000317);
- [male organism](http://purl.obolibrary.org/obo/UBERON_0003101), [pronotum](http://purl.obolibrary.org/obo/AISM_0000059): [convex](http://purl.obolibrary.org/obo/PATO_0001355);

<a href="https://www.gbif.org/species/9555912"><img src="https://raw.githubusercontent.com/sergeitarasov/PhenoScript/main/examples/img/H_sicardi.jpg" alt="Helictopleurus sicardi" title="Helictopleurus sicardi" width="300" /></a>

Let's describe some traits of a dung beetle from the figure above. It is a male phenotype of the species [_Helictopleurus sicardi_](https://www.gbif.org/species/9555912) (Coleoptera: Scarabaeinae)  that occurs in Madagascar.


We will describe the traits in Phenoscript language in VScode, followed by converting it into OWL format and annotated natural language description in Markdown format using Phenospy package. [Here is the full version of this tutorial](https://github.com/sergeitarasov/PhenoScript/tree/main/examples/github_examples/Quick_start).

# Requirements

First, install [Phenoscipt VS Code extension](https://github.com/sergeitarasov/PhenoScript/wiki/Configure-Phenoscript-VS-Code) and [Phenospy package](https://github.com/sergeitarasov/PhenoScript/wiki/Install-Phenospy).

*Note that to start using Phenoscript, one must first configure snippets in the `phs-config.yaml` file. Phenoscript extension comes with pre-cooked snippets from insect and uberon ontologies by default, which we will use in this tutorial (no separate configuration is required).*


# Phenoscript Description

1. Open VS Code, create the file called `my_sicardi.phs` and save it to a separate working directory.
2. Copy-paste the text below into 'my_sicardi.ph'. Save the file again. Done!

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

This simple Phenoscript description states that the male labelled 'Helictopleurus sicardi' has a black protibia and a convex pronotum.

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

Note, Phenoscript has the following syntax features. The symbol `:` represents a personilized tag that is any alphanumeric ID (i.e., `id-1`); this indicates that a node is the same across different lines of the code. This tag prevents us from having three different individuals (nodes) referring to `uberon-male_organism`. Furthermore, the symbols `>` and `>>` are aliases which serve as shortcuts to indicate `has part` and `bearer of` relationships respectively.

[Introduction to Phenoscript](https://github.com/sergeitarasov/PhenoScript/wiki/Introduction-to-Phenoscript-Language) provides detailed descriptions of the language's rules.


# Converting Phenoscript to OWL and Markdown 

1. In your working directory, create two subdirectories `output` and `md`.
2. Download the following `phs-config.yaml` file, open it and change the snippet folder (`snippet-dir`) to your snippet directory in VScode. The file's comments will help you locate VScode's snippet folder. The file `phs-config.yaml` contains all the necessary information for converting PHS into OWL.
3. Copy-paste the code from below into the new Python file (any name). This code reads in the Phenoscript `phs` file, transforms it into XML and OWL formats (the files are stored in the output folder), and then converts the OWL file into annotated natural language description (the file is saved in the md folder).

  ```py

  from phenospy import *
  import os

  # Get the current directory
  current_dir = os.getcwd()

  # -----------------------------------------
  # ARGUMENTS
  # -----------------------------------------
  phs_file    = os.path.join(current_dir, 'my_sicardi.phs')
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

4. Open the Markdown file `H_sicardi.md` from the `md` folder in VScode and click Ctrl+Shift+V (Ctrl+Shift+V on macOS). The Markdown will be rendered into a formatted document that looks like this:

<!-- Helictopleurus sicardi -->
- [male organism](http://purl.obolibrary.org/obo/UBERON_0003101), [protibia](http://purl.obolibrary.org/obo/AISM_0000067): [black](http://purl.obolibrary.org/obo/PATO_0000317);
- [male organism](http://purl.obolibrary.org/obo/UBERON_0003101), [pronotum](http://purl.obolibrary.org/obo/AISM_0000059): [convex](http://purl.obolibrary.org/obo/PATO_0001355);
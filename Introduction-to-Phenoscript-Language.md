Here are all the general rules for writing Phenoscript descriptions.

## Comments

The comments are indicated by the symbol `#`.

## Aliases:

In semantic descriptions, most edges refer to the object properties, such as `has_part`, `bearer_of`, and their inverses. To improve the readability of Phenoscript descriptions, aliases can be used instead of those long labels. Phenoscript has the following aliases:

- `>` [has_part](http://purl.obolibrary.org/obo/BFO_0000051)
- `<` [part_of](http://purl.obolibrary.org/obo/BFO_0000050)
- `>>` [has_characteristic (=bearer of)](http://purl.obolibrary.org/obo/RO_0000053)
- `<<` [inheres_in](http://purl.obolibrary.org/obo/RO_0000052)
- `->` [encircles](http://purl.obolibrary.org/obo/AISM_0000078)
- `<-` [encircled_by](http://purl.obolibrary.org/obo/AISM_0000079)
- `|>|` [increased_in_magnitude_relative_to](http://purl.obolibrary.org/obo/RO_0015007)
- `|<|` [decreased_in_magnitude_relative_to](http://purl.obolibrary.org/obo/RO_0015008)

Aliases can be customized by the user. The instructions will follow.

## Code Blocks

Phenoscript requires semantic statements to be declared within OTU (Operational Taxonomic Unit) code blocks. As a general rule, an OTU block corresponds to a particular species or specimen. There are two sublocks in each OTU block. A sublock DATA contains statements regarding metadata for an OTU. Statements about traits are included in the sublock TRAITS. Curly braces are used to define blocks and subblocks. There can be multiple OTU blocks in a Phenoscript file. To insert use snippet `tmp insert OTU`.

```py
# this is a comment
OTU = { # OTU block
  DATA = {} # DATA subblock
  TRAITS = {} # TRIATS subblock
}
```

## Semantic Statements

A Phenoscript statement consists of a sequence of nodes (N) and edges (.E). Edges are defined by the preceding dot `.` symbol, which is inserted automatically when snippets are selected. Each statement should begin and end with a node. The nodes are followed by edges, which specify the relationships between the nodes. Node-edge sequences may be as long as necessary. The semantic statement is closed with a semicolon `;`.

```py
# Correct statement
N .E N .E N;
# Incorrect statement
N .E N .E;
```

## Nodes: `N`

There are three types of nodes: **class nodes**, **numerical nodes**, and **string nodes**.

- **Class nodes.** The class nodes correspond to the ontology classes. A class node is created by selecting the appropriate term from the snippets marked with (C), which indicates it is an ontology class. Creating a node  in Phenoscript with the a snippet of a particular class X will result in an individual belonging to that class X.

- **Numerical nodes.** There are two subtypes of numerical nodes: integers and reals. These nodes have different usage. As an example, integers are used to indicate the number of digits, while reals are used to indicate length and other real-valued entities.

  - **Integer node** is identified by specifying an integer value (e.g., 2).
  - **Real node** is identified by specifying a decimal number (e.g., 2.0). 

- **String nodes.** The string nodes are defined using single quotes (' ') or double quotes (" "). Users can define any string they wish.


<details>

  <summary><b><i>:mag: Example: Click to Expand</b></i></summary>
  
  ```py

OTU = {
  DATA = {
    uberon-male_organism:id-1 .rdfs-label 'Helictopleurus sicardi';
  }

  TRAITS = {
    uberon-male_organism:id-1 >> pato-length .iao-is_quality_measured_as 
      iao-measurement_datum:md-92e99a .iao-has_measurement_unit_label unit-millimeter;
		  
    iao-measurement_datum:md-92e99a .iao-has_measurement_value 2.0;
  }
}
  ```

All nodes in this example are class nodes except 'Helictopleurus sicardi' (string node) and '2.0' (real node). Here is the semantic graph:

  ```mermaid
  graph LR

      A(uberon-male_organism:id-1) -- .rdfs-label --> B(<font color=black>Helictopleurus sicardi)
      A(uberon-male_organism:id-1) -- .bearer_of --> C(pato-length)
      C(pato-length) -- .iao-is_quality_measured_as --> C1(measurement_datum:md-92e99a)
      C1(measurement_datum:md-92e99a) -- .iao-has_measurement_unit_label --> Un(unit-millimeter)
      C1(measurement_datum:md-92e99a) -- .iao-has_measurement_value --> Val(2.0)

      linkStyle default stroke:#0077be
      linkStyle 0 stroke:orange
      linkStyle 4 stroke:green
      style Val fill:green
      style B fill:orange   ;

  ```

</details>






## Edges: `.E`

Edges correspond to **object properties (OP)**, **data properties (DP)**, and **annotation properties (AP)** in ontology. VSCode Snippets indicate edge type as (OP), (DP), or (AP) respectively. 

Due to the fact that Phenoscript does not check whether the edge type has been used correctly, the user should be vigilant in using them. For instance: 
- **OP edge** can only link class nodes with other class nodes. 
- **DP edge** is only capable of linking class nodes with strings or numerical nodes. 
- **AP edge** can link two nodes of any type. 

Note, the OP and DP edges are those that will be used when reasoning about ontologies. AP edges serve merely as annotations and are not used for reasoning.

<details>

  <summary><b><i>:mag: Example: Click to Expand</b></i></summary>
  
  ```py

OTU = {
  DATA = {
    uberon-male_organism:id-1 .rdfs-label 'Helictopleurus sicardi';
  }

  TRAITS = {
    uberon-male_organism:id-1 >> pato-length .iao-is_quality_measured_as 
      iao-measurement_datum:md-92e99a .iao-has_measurement_unit_label unit-millimeter;
		  
    iao-measurement_datum:md-92e99a .iao-has_measurement_value 2.0;
  }
}
  ```

In this example all edges are OPs except '.rdfs-label' (AP) and '.iao-has_measurement_value' (DP). Here is the semantic graph:

  ```mermaid
  graph LR

      A(uberon-male_organism:id-1) -- .rdfs-label --> B(<font color=black>Helictopleurus sicardi)
      A(uberon-male_organism:id-1) -- .bearer_of --> C(pato-length)
      C(pato-length) -- .iao-is_quality_measured_as --> C1(measurement_datum:md-92e99a)
      C1(measurement_datum:md-92e99a) -- .iao-has_measurement_unit_label --> Un(unit-millimeter)
      C1(measurement_datum:md-92e99a) -- .iao-has_measurement_value --> Val(2.0)

      linkStyle default stroke:#0077be
      linkStyle 0 stroke:orange
      linkStyle 4 stroke:green
      style Val fill:green
      style B fill:orange   ;

  ```

</details>










## Node Lists: `(N1, N2, N3)`

A node list enables a node to be linked with multiple nodes by using compact notation. The node list is defined by parentheses `(...)`. A statement such as `N1 .E (N2, N3, N4)` indicates that N1 is linked to each node in the list (i.e., N2, N3, N4) through .E.


<details>

  <summary><b><i>:mag: Example: Click to Expand</b></i></summary>
  
  ```py

OTU = {
  DATA = {
    uberon-male_organism:id-1 .rdfs-label 'Helictopleurus sicardi';
  }

  TRAITS = {
    uberon-male_organism:id-1 > (aism-protibia, aism-mesotibia) >> pato-red; 
   }
}

  ```

This example translates into graph as:

  ```mermaid
  graph LR

      A(uberon-male_organism:id-1) -- .rdfs-label --> B(<font color=black>Helictopleurus sicardi)
      A(uberon-male_organism:id-1) -- .has_part --> C(aism-protibia)
      A(uberon-male_organism:id-1) -- .has_part --> C1(aism-mesotibia)
      C(aism-protibia) -- .bearer_of --> R(pato-red)
      C1(aism-mesotibia) -- .bearer_of --> R(pato-red)

      linkStyle default stroke:#0077be
      linkStyle 0 stroke:orange
      style B fill:orange   ;

  ```

</details>








## Nested Node Lists: `(N1 .E N2)`

A nested list is similar to a node list, but it defines more complex relationships. A nested list statement such as `N1 .E1 (N2 .E2 N3)` indicates that N1 is linked to each node in the list (i.e., N2 and N3) by .E1. In addition, N2 is linked to N3 by .E2. 

It is unclear how useful this construct will be and whether it will be used frequently. It is best to avoid using it without any valid reason for now.


<details>

  <summary><b><i>:mag: Example: Click to Expand</b></i></summary>
  
  ```py


OTU = {
  DATA = {
    uberon-male_organism:id-1 .rdfs-label 'Helictopleurus sicardi';
  }

  TRAITS = {
    uberon-male_organism:id-1 > (aism-protibia > aism-cuticular_seta); 
    }
}

  ```

This example translates into graph as:

  ```mermaid
  graph LR

      A(uberon-male_organism:id-1) -- .rdfs-label --> B(<font color=black>Helictopleurus sicardi)
      A(uberon-male_organism:id-1) -- .has_part --> C(aism-protibia)
      A(uberon-male_organism:id-1) -- .has_part --> C1(aism-cuticular_seta)
      C(aism-protibia) -- .has_part --> C1(aism-cuticular_seta)

      linkStyle default stroke:#0077be
      linkStyle 0 stroke:orange
      style B fill:orange   ;

  ```

</details>







## Negation Operator: `!`

Negation is expressed using the operator `!`. In Phenoscript, it is used to indicate the absence of a particular structure. It should be placed before the relevant edge. For instance, the statement `uberon-organism !> eyes` indicates that the eyes are absent. In this example, Phenoscript creates an individual that belongs to the class `uberon-organism` and to the class `not (has_part some eye)`. There will be no separate individual for the class `eye`, since the absence of eyes indicates a lack of observation and therefore of the individual that defines that observation. 

Note, only certain edges can be used with `!` since many negations may have no ontological meaning or no available models to reason about this meaning. So far, negations should only be used in conjunction with certain OP edges (e.g., `has_part` and `encircles`).


<details>

  <summary><b><i>:mag: Example: Click to Expand</b></i></summary>
  
  ```py


OTU = {
  DATA = {
    uberon-male_organism:id-1 .rdfs-label 'Helictopleurus sicardi';
  }

  TRAITS = {
    uberon-male_organism:id-1 !> aism-protibia; 
    }
}

  ```

This example means that protibia are absent. Its semantic graph is:

  ```mermaid
  graph LR

      A("uberon-male_organism:id-1<br>AND<br>NOT (has_part SOME aism-protibia)") -- .rdfs-label --> B(<font color=black>Helictopleurus sicardi)

      linkStyle default stroke:#0077be
      linkStyle 0 stroke:orange
      style B fill:orange   ;

  ```

</details>








## Personalized Tags: `:`

Phenoscript tags are used to identify the same individual in different parts of the file, since statements about the same individual may appear on different lines. A personalized tag, which is an alphanumeric identifier attached to the node via `:` operator, can be used to indicate that individuals in different lines are the same. When individuals are not tagged, Phenoscript treats them as separate individuals and assigns them unique identifiers. In order to avoid illogical statements, tags are needed. An illogical example would be a species having two heads, or traits from the same organism being associated with different individuals.

Any alphanumeric expression can be used as a tag. Instead of constantly creating new tags, you can use the snippet *id tag*, which generates a random alphanumeric string that is unique across all statements.



<details>

  <summary><b><i>:mag: Example: Click to Expand</b></i></summary>
  
### With Tag:

  ```py


OTU = {
    DATA = {
      uberon-male_organism:id-1 .rdfs-label 'Helictopleurus sicardi';
    }

    TRAITS = {
      uberon-male_organism:id-1 > aism-protibia; 
    }
}

  ```

  ```mermaid
  graph LR

      A("uberon-male_organism:id-1") -- .rdfs-label --> B(<font color=black>Helictopleurus sicardi)
      A("uberon-male_organism:id-1") -- .has_part --> C(aism-protibia)

      linkStyle default stroke:#0077be
      linkStyle 0 stroke:orange
      style B fill:orange   ;

  ```

---

### Without Tag:

  ```py


OTU = {
    DATA = {
      uberon-male_organism .rdfs-label 'Helictopleurus sicardi';
    }

    TRAITS = {
      uberon-male_organism > aism-protibia; 
    }
}

  ```

  ```mermaid
  graph LR

      A("uberon-male_organism") -- .rdfs-label --> B(<font color=black>Helictopleurus sicardi)
      D("uberon-male_organism") -- .has_part --> C(aism-protibia)

      linkStyle default stroke:#0077be
      linkStyle 0 stroke:orange
      style B fill:orange   ;

  ```

</details>








## Command Lists: `[...]`

The command list is defined by square brackets `N[...]` that follow a class node to which it refers. The Phenoscript compiler will execute commands specified in the list. Currently, only four commands are available that provide higher-level operations on edges and nodes.

The available commands:

- `linksTraits` (*Usage:* `[linksTraits = True]`). By using this command, traits can be linked to specific organisms for downstream queries. As soon as a node in the DATA subblock is marked as `linksTraits = True`, it will be related to all other nodes in the TRAITS subblock via the [has_trait](https://github.com/sergeitarasov/PhenoScript/PHS_0000017) annotation. Only use the linksTraits command for organismal nodes.

  <details>

    <summary><b><i>:mag: Example: Click to Expand</b></i></summary>
    
    ```py


  OTU = {
      DATA = {
        uberon-male_organism:id-1[linksTraits = True] .rdfs-label 'Helictopleurus sicardi';
      }

      TRAITS = {
        uberon-male_organism:id-1 > aism-protibia >> pato-red; 
      }
  }

    ```

  The semantic graph is below (the self-loop via *has_trait* for *uberon-male_organism:id-1* is not shown dur to rendering problem on github).

    ```mermaid
    graph LR

        A(uberon-male_organism:id-1) -- .rdfs-label --> B(<font color=black>Helictopleurus sicardi)
        A(uberon-male_organism:id-1) -- .has_part --> C(aism-protibia)
        C(aism-protibia) -- .bearer_of --> R(pato-red)
        A(uberon-male_organism:id-1) -- .has_trait --> C(aism-protibia)
        A(uberon-male_organism:id-1) -- .has_trait --> R(pato-red)
        

        linkStyle default stroke:#0077be
        linkStyle 0 stroke:orange
        linkStyle 3 stroke:orange
        linkStyle 4 stroke:orange
       
        style B fill:orange   ;

    ```

  </details>



- `exclude` (*Usage:* `[exclude = True]`). By using this command, a node in the TRAITS subblock is excluded from being linked via `has_trait` annotation with a `linksTraits = True` node. When you use individuals from different OTUs in the TRAITS subblock, you must use this command. A good example of this would be when comparing entity of one OTU with another.


  <details>

    <summary><b><i>:mag: Example: Click to Expand</b></i></summary>
    
    ```py
  # first OTU
  OTU = {
      DATA = {
        uberon-male_organism:id-1[linksTraits = True] .rdfs-label 'Helictopleurus sicardi';
      }

      TRAITS = {
        uberon-male_organism:id-1 > aism-protibia >> pato-length:id-1L |>| pato-length:id-2L[exclude = True]; 
      }
  }

  # second OTU
  OTU = {
      DATA = {
        uberon-male_organism:id-2[linksTraits = True] .rdfs-label 'Helictopleurus quadripunctatus';
      }

      TRAITS = {
        uberon-male_organism:id-2 > aism-protibia >> pato-length:id-2L |<| pato-length:id-1L[exclude = True];
      }
  }

    ```

  The individuals *pato-length:id-1L* and *pato-length:id-1L* belong to different specimens and, thereby, [has_trait](https://github.com/sergeitarasov/PhenoScript/PHS_0000017) annotation should not link: (i) *uberon-male_organism:id-1* with *pato-length:id-2L*, and (ii) *uberon-male_organism:id-2* with *pato-length:id-1L* . This is indicated by `[exclude = True]`. 
  
  For the descriptions above, the sematic graph where .has_trait links are omitted for vizualizations is: 

    ```mermaid
    graph LR

        A(uberon-male_organism:id-1) -- .rdfs-label --> B(<font color=black>H. sicardi)
        A(uberon-male_organism:id-1) -- .has_part --> C(aism-protibia)
        C(aism-protibia) -- .bearer_of --> L1(pato-length:id-1L)
        L1(pato-length:id-1L) -- increased_in_magnitude_relative_to --> L2(pato-length:id-2L)
        A2(uberon-male_organism:id-2) -- .rdfs-label --> B2(<font color=black>H. quadripunctatus)
        C2(aism-protibia) -- .bearer_of --> L2(pato-length:id-2L)
        L2(pato-length:id-2L)  -- decreased_in_magnitude_relative_to --> L1(pato-length:id-1L)
        A2(uberon-male_organism:id-2) -- .has_part --> C2(aism-protibia)


        linkStyle default stroke:#0077be
        linkStyle 0 stroke:orange
        linkStyle 4 stroke:orange
        style B2 fill:orange 
        style B fill:orange   ;

    ```
    Here is the part of that graph that depicts only *.has_trait* and *.rdfs-label* links:

    ```mermaid
    graph LR

        A(uberon-male_organism:id-1) -- .rdfs-label --> B(<font color=black>H. sicardi)
        A(uberon-male_organism:id-1) -- .has_trait --> C(aism-protibia)
        A(uberon-male_organism:id-1) -- .has_trait --> L1(pato-length:id-1L)
        A2(uberon-male_organism:id-2) -- .rdfs-label --> B2(<font color=black>H. quadripunctatus)
        A2(uberon-male_organism:id-2) -- .has_trait --> L2(pato-length:id-2L)
        A2(uberon-male_organism:id-2) -- .has_trait --> C2(aism-protibia)


        linkStyle default stroke:#0077be
        linkStyle 0 stroke:orange
        linkStyle 1 stroke:orange
        linkStyle 2 stroke:orange
        linkStyle 3 stroke:orange
        linkStyle 4 stroke:orange
        linkStyle 5 stroke:orange
        style B2 fill:orange 
        style B fill:orange   ;

    ```

  </details>





- `this` (*Usage:* `[this = True]`). By using this command, an alias will be created that allows a node to be referenced by the keyword `this` within the TRAITS subblock. For instance, in the TRAITS subblock, an organism (specified in the DATA subblock) must be linked to trait statements via `has_part`. A personalized tag is attached to each organism individual, which makes copying and pasting it through lines a time-consuming task. In this case, you can mark the organism node as `this = True` and refer to it as `this`.

  <details>

  Below are two equivalent versions of the code.

    <summary><b><i>:mag: Example: Click to Expand</b></i></summary>
    
    ```py

  # Version 1:
  OTU = {
      DATA = {
        uberon-male_organism[this = True] .rdfs-label 'Helictopleurus sicardi';
      }

      TRAITS = {
        this > aism-protibia >> pato-red; 
      }
  }

  # Version 2:
  OTU = {
      DATA = {
        uberon-male_organism:id-1 .rdfs-label 'Helictopleurus sicardi';
      }

      TRAITS = {
        uberon-male_organism:id-1 > aism-protibia >> pato-red; 
      }
  }

    ```

  </details>


- `cls` (*Usage:* `[cls = <class node>]`). An individual's multiclass membership can be specified using `cls` command. For example, `cls='dwc-Organism'` assigns the node to class `dwc-Organism`. A command list may contain more than one cls statement.

  <details>

  The code below places the individual *uberon-male_organism* in two classes: uberon-male_organism and dwc-Organism.

    <summary><b><i>:mag: Example: Click to Expand</b></i></summary>
    
    ```py


  OTU = {
      DATA = {
        uberon-male_organism[cls = 'dwc-Organism', this = True] .rdfs-label 'Helictopleurus sicardi';
      }

      TRAITS = {
        this > aism-protibia >> pato-red; 
      }
  }

    ```

    ```mermaid
    graph LR

        A("uberon-male_organism<br>AND<br>dwc-Organism") -- .rdfs-label --> B(<font color=black>Helictopleurus sicardi)
        A("uberon-male_organism<br>AND<br>dwc-Organism") -- .has_part --> C(aism-protibia)

        linkStyle default stroke:#0077be
        linkStyle 0 stroke:orange
        style B fill:orange   ;

    ```


  </details>




This [directory tree](../blob/main/directory_tree.md) gives an overview of all the research aids that are currently published

#### Level 0

The Level 0, or Toplevel research aid acts as dataprovider for the [landing page](https://app.colonialcollections.nl/en) and is therefore different then research aids on level 1, 2 and 3. The content of the Level 0 yaml-file relates to the frontend as follows:

  - The `Content:` section that starts at line 7, relates to the introductory text on the landing page of the frontend.
  - The `Breakdown:` section that starts at line 18 provides the structure for the frontend and contains three lists:
    - The list `"Provenance research into colonial collections":` containing the research aids of [level 1](https://github.com/colonial-heritage/research-aids/tree/main/published/niveau1)
    - The list `"Themes and categories":` containing the thematic level 2 research aids, that in itself are lists for relevant level 3 research aids
    - The list `"Locations":` containing the region focussed level 2 research aids

The listings can be amended to the prefered order, there are is no standard rule. When no specific order is preferred, stick to an alphabetical order. 

#### Level 1

The research aids on [level 1](https://github.com/colonial-heritage/research-aids/tree/main/published/niveau1) consist of general texts about writing provenance reports, the Dutch landscape of heritage institutions and other introductory material. Due to their general nature, there are only few of these research aids and they contain mainly text. Although the yaml files of level 1 research aids follow a certain structure, this is less strict than for research aids on level 2 and 3. See for an example the research aid of [Doing research](https://github.com/colonial-heritage/research-aids/blob/main/published/niveau1/English/DoingResearch.yml) or the [level 1 template](https://github.com/colonial-heritage/research-aids/blob/main/yaml_templates/Level1_template.yml).

#### Level 2

The second tier of the hierarchy, [level 2](https://github.com/colonial-heritage/research-aids/tree/main/published/niveau2), is made up of two main strands: themes/categories and regions. At the same time they act as an umbrella for level 3 research aids that go in detail into specific topics. Level 2 research aids are intended for general topics concerning the ways in which objects came to the Netherlands during the colonial period. Specific institutions, individuals and organisations are discussed in level 3 research aids. 
  
For a detailed description of the structure and contents of a level 2 research aid, see the [level 2 template](https://github.com/colonial-heritage/research-aids/blob/main/yaml_templates/Level2_template.yml).

#### Level 3

Finally, [level 3](https://github.com/colonial-heritage/research-aids/tree/main/published/niveau3) research aids contain information about specific entities, actors and concepts related to the collection of objects in a colonial context. They fit to the categories created by level 2 research aids.    
  
For a detailed description of the structure and contents of a level 3 research aid, see the [level 3 template](https://github.com/colonial-heritage/research-aids/blob/main/yaml_templates/Level3_template.yml).
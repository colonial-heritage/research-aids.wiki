### [Level 0](../blob/main/published/niveau0)

The Level 0, or Toplevel research aid acts as dataprovider for the [landing page](https://app.colonialcollections.nl/en) and is therefore different then research aids on level 1, 2 and 3. The content of the Level 0 yaml-file relates to the frontend as follows:

  - The `Content:`-section that starts at line 7, relates to the introductory text on the landing page of the frontend. This text currently contains a disclaimer about the changeability of the website and an introduction to the website.
  - The `Breakdown:`-section that starts at line 18 provides the structure for the frontend and contains three lists:
    - The list `"Provenance research into colonial collections":` containing the research aids of level 1
    - The list `"Themes and categories":` containing the thematic level 2 research aids, that in itself are lists for relevant level 3 research aids
    - The list `"Locations":` containing the region focussed level 2 research aids

The listings can be amended to the prefered order, there are is no standard rule. When no specific order is preferred, stick to an alphabetical order. 

### [Level 1](../blob/main/published/niveau1)

The research aids on level 1 consist of general texts about writing provenance reports, the landscape of heritage institutions and other introductory materials. Due to their general nature, there are only few such documents and they contain mainly text. Although the yaml files of level 1 research aids follow a certain structure, this is less strict than for research aids on level 2 and 3. See for an example the research aid of [Doing research](../blob/main/published/niveau1/Dutch/DoingResearch_20240425.yml) or the [level 1 template](../blob/main/yaml templates/Level1_template.yml).

### [Level 2](../blob/main/published/niveau2)

The second tier of the hierarchy is made up of descriptions of broad topics, major actors and concepts in the colonial context, such as the Dutch colonial army. Guides on this level will be a main point of entry into the Datahub and provide context. There will be several dozens of such guides and they are thus treated as data, an example translation into YAML can be found in [Leger_en_Marine.yaml](./niveau2/Leger_en_Marine.yaml).

### [Level 3](../blob/main/published/niveau3)

Finally, on the third level, there is additional information about specific entities, actors and concepts related to and active in the colonial context. These guides are data already from their origin, as there can be arbitrarily many, and they should be treated as such, i.e. live next to/in the data in the Datahub. An example of the Kunsthandel van Lier guide translated into YAML is [Kunsthandel_van_Lier.yam;l](./niveau3Kunsthandel_van_Lier.yaml).

### [Overview of the currently published Digital Research Aids](../blob/main/directory_tree.md)
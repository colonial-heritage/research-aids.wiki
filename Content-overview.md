This [directory tree](../blob/main/directory_tree.md) gives an overview of all the research aids that are currently published

### [Level 0](../blob/main/published/niveau0)

The Level 0, or Toplevel research aid acts as dataprovider for the [landing page](https://app.colonialcollections.nl/en) and is therefore different then research aids on level 1, 2 and 3. The content of the Level 0 yaml-file relates to the frontend as follows:

  - The `Content:`-section that starts at line 7, relates to the introductory text on the landing page of the frontend. This text currently contains a disclaimer about the changeability of the website and an introduction to the website.
  - The `Breakdown:`-section that starts at line 18 provides the structure for the frontend and contains three lists:
    - The list `"Provenance research into colonial collections":` containing the research aids of level 1
    - The list `"Themes and categories":` containing the thematic level 2 research aids, that in itself are lists for relevant level 3 research aids
    - The list `"Locations":` containing the region focussed level 2 research aids

The listings can be amended to the prefered order, there are is no standard rule. When no specific order is preferred, stick to an alphabetical order. 

### [Level 1](../blob/main/published/niveau1)

The research aids on [level 1](../blob/main/published/niveau1) consist of general texts about writing provenance reports, the landscape of heritage institutions and other introductory materials. Due to their general nature, there are only few such documents and they contain mainly text. Although the yaml files of level 1 research aids follow a certain structure, this is less strict than for research aids on level 2 and 3. See for an example the research aid of [Doing research](../blob/main/published/niveau1/Dutch/DoingResearch_20240425.yml) or the [level 1 template](../../blob/main/yaml_templates/Level1_template.yml).

### [Level 2](../blob/main/published/niveau2)

The second tier of the hierarchy, [level 2](../blob/main/published/niveau2), is made up of two main strands: themes/categories and regions. At the same time they act as an umbrella for level 3 research aids that go in detail into specific topics.  

Current themes/categories covered by level 2 research aids are:
* [Army and navy personnel in colonised territories](../blob/main/published/niveau2/English/MilitaryAndNavy_20240417.yml)
* [Civil servants in colonised territories](../blob/main/published/niveau2/English/CivilServants_20240316.yml)
* [Museums and collections](../blob/main/published/niveau2/English/Museum_20250113.yml)
* [Scientific research in colonised territories](../blob/main/published/niveau2/English/Science_20240821.yml)
* [The trade in objects from a colonial context](../blob/main/published/niveau2/English/Trade_20240316.yml)

Current regions/countries covered by level 2 research aids are:
* [Aruba, Bonaire and Curaçao](../blob/main/published/niveau2/English/ArubaBonaireCuracao_20250619.yml)
* [Ghana](../blob/main/published/niveau2/English/Ghana_20250901.yml)
* [Saba, Sint Eustatius and Sint Maarten](../blob/main/published/niveau2/English/SabaStEustatiusStMaarten_202501619.yml)

For a detailed description of the structure and contents of a level 2 research aid, see the [level 2 template](../../blob/main/yaml_templates/Level2_template.yml).

### [Level 3](../blob/main/published/niveau3)

Finally, [level 3](../blob/main/published/niveau3) research aids contain additional information about specific entities, actors and concepts related to the collection of objects in a colonial context. They fit to the categories created by level 2 research aids. For a detailed description of the structure and contents of a level 3 research aid, see the [level 3 template](../../blob/main/yaml_templates/Level3_template.yml).
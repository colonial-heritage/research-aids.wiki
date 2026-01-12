#### How do I add new research aid?

To create a new research aid, you first have to add a new yaml file to the relevant folder (Level 1, 2 or 3) in the review folder. **Only when a research aid is completely finished, checked and translated, it can be posted in the _published_ folder.** In GitHub, to add a new file, you need to navigate to the relevant folder and click 'add file' followed by 'create a new file'. When naming the new file, it is important to end the name with the suffix '.yml', otherwise the system doesn't know you want to create a yaml file.

After having added a new yaml file it is time to fill the file with the needed components. The easiest way is to copy the contents of a template for the relevant level. When you want to create a new level 1 research aid, you copy the contents of the level 1 yaml template. You can find the templates in the [template folder](../tree/main/yaml_templates).

#### How do I fill the research aid with information?

Filling in a yaml template is quite self-explanatory. However, there are a few details that need to be taken into consideration. 

- Editing the files can be done through the GitHub, but easier is via Visual Studio Code or Notepad++, which can be linked to the Github.
- Information should always be filled in within double quotation marks ("..."). For example: `Title: "Koninklijk Bataviaasch Genootschap van Kunsten en Wetenschappen"`. Only in the `Main-text:` section the double quotation marks are not needed.
- When filling in research aids in the `RelatedAides` section, stick to the given format. For example:

`  - "Civil servants in colonised territories":`  
`      link: "niveau2/English/CivilServants_20240316.yml"`  
`      rel_type: "see also"`
- The `Main-text:`
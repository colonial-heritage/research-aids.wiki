#### How do I add new research aid?

To create a new research aid, you first have to add a new yaml file to the relevant folder (Level 1, 2 or 3) in the _review_ folder.  
  
**Only when a research aid is completely finished, checked and translated, it can be uploaded to the _published_ folder.**   
  
In GitHub, to add a new file, navigate to the relevant folder and click 'add file' followed by 'create a new file'. When naming the new file, it is important to end the name with the suffix '.yml', otherwise the system doesn't know you want to create a yaml file.

After having added a new yaml file it is time to fill in the file with the needed content. The easiest way is to copy the contents of a template for the relevant level. When you want to create a new level 1 research aid, you copy the contents of the level 1 yaml template. You can find the templates in the [template folder](../tree/main/yaml_templates).

#### How do I fill the research aid with information?

Filling in a yaml template is quite self-explanatory. However, there are a few details that need to be taken into consideration. 

- Editing the files can be done through GitHub, but easier is via [Visual Studio Code](https://code.visualstudio.com/) or [Notepad++](https://notepad-plus-plus.org/), which can be synched to Github.
- Content should always be given within double quotation marks ("..."). For example: `Title: "Koninklijk Bataviaasch Genootschap van Kunsten en Wetenschappen"`. Only in the `Main-text:` section the double quotation marks are not needed. When you want to leave section blank, please note `[]`. For example: `Name variations: []`.
- The `Title:` of the research aid should correspond to the _current_ title of the entity that you're writing about. Previous names can be given under `Name variations:`.
- The `Abstract:` serves as a short, overviewing introduction to the research aid of around 50 words. It should provide users at a glance if the aid is relevant for their research or not.  
- You should stick to the given format when filling in the `RelatedAides` section. For example:

    `- "Civil servants in colonised territories":`  
    `    link: "niveau2/English/CivilServants_20240316.yml"`  
    `    rel_type: "see also"`  

Otherwise the pipeline will not function correctly resulting in the research aid not being uploaded to the front-end.
- The `Relevant data:` section serves to provide - surprise, surprise - relevant data regarding the topic of the research aid. Note that content in most sections needs to be provided as a _[list](https://docs.ansible.com/projects/ansible/latest/reference_appendices/YAMLSyntax.html#yaml-basics)_ instead of a _string_. As for the rest:
  - `Identifiers:`: provide a link to a relevant identifier of the research aid topic (mostly a WikiData link. Make sure to use the _Concept URI_ of a WikiData page, which you find under 'Tools'.
  - `Name variations:`: gives the possibility to provide other or previous names of the entity that is the topic of the research aid.
  - `Tags:`: provide keywords related to the topic of the research aid. Divided into 
    - `Activity:` (What kind of entity is it (Museum, researcher, scientific institute), provide a keyword with a relevant thesaurus entity (preferable from [AAT](https://www.getty.edu/research/tools/vocabularies/aat/)). 
    - `Type of objects:` (What kind of objects does the entity hold (ethnographic objects, natural history objects), provide a keyword with a relevant thesaurus entity (preferable from [AAT](https://www.getty.edu/research/tools/vocabularies/aat/)).
    - `Geographical:` (From what regions does the collection of the entity derive (Indonesia, Suriname, South America), provide a keyword with a relevant [GeoNames](https://www.geonames.org/) entity (which should be in the form of `https://sws.geonames.org/your-preferred-entity/).
  - `Period of activity`: provide the day when the entity came into existence and came to an end. When there is no end date - meaning that the entity is still active, use `Year of end: []`.
  - `Collections:`: here you can provide relevant information regarding the collection held by the topical entity of the research aid in the given format. However, this data field is currently _not_ used for any front-end purposes.
- The `Main-text:` section is where you provide the text of the research aid. This is done with the use of MarkDown notation, see this [cheat sheet](https://www.markdownguide.org/cheat-sheet/) for more information about writing in MarkDown. To see a preview of your MarkDown text, you can use this [previewer](https://markdownlivepreview.com/). In general the lay out is as follows:  

    `Main-text:`  
    `  content: |`  
    `    ### History of the topic of the research aid`  
    `    [A text of about 100-500 words about the history of the research aid topic]`  
      
    `    [Image, if necessary and applicable]`  
      
    `    ### Provenance research`  
    `    [A text of about 100-500 words with relevant information to conduct provenance research into the topic of the research aid]`  
    `  content-type: text/markdown`
- The `Sources:` section is divided into `Primary sources:` (Archival materials) and `Secondary sources:` (Books, articles, websites, etc.). Relevant content should be provided in the given format:  
     
    `- Type of source: "Publicatie"`   
    Indicate what kind of source it is.  
        
    `  Name: "Verhandelingen van het Bataviaasch Genootschap der Kunsten en Wetenschappen"`  
    Give the name of the source. For archives, stick to the notation recommended by the archive and for literature use Chicago end note notation.  
        
    `  Link:`  
    `    - URL: "https://www.biodiversitylibrary.org/bibliography/7371"`  
    Provide a (permanent) URL to the source. For literature, this can also be a link to [WorldCat](https://search.worldcat.org/).  
     
    `  Description and remarks: "Het tijdschrift dat vanaf 1779 door het Bataviaasch Genootschap werd gepubliceerd. Op de website van de Biodiversity Heritage Library zijn veel edities terug te vinden."`  
    Give a short description of the source.  
- `editing_metadata:` section serves as a logbook. Every time major changes are maid to the research aid (new text, translation, review, etc.) this should be logged through the given format:  
    `- date: (mandatory (yyyy-mm-dd))`  
    `  applies_to: (optional, indicate what part has been affected by the adjustment)`  
    `  author: (mandatory, indicate who made the adjustment)`  
    `  role: (mandatory, indicate what the role of the author is (author, reviewer, translator))`  
    `  editing_notes: (optional, indicate what the adjustments entailed)`  
  
#### How do I maintain a research aid?  
  
Similar to filling in a research aid template, maintaining existing research aids also is quite self-explanatory and similar to making adjustments to a word-file. These are some things to consider when making adjustments to existing research aids:  
- If you make an adjustment to a Dutch research aid, make sure to also make that adjustment to the English version (and vice versa).  
- If you make major adjustments (removing large pieces of text, new translation, etc.), make sure to log these in the `editing_metadata:` section. 
  
  
  
 

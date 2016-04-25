The two scripts **(po2json.sh and json2po.sh)** are used to convert our json language files to weblate po files and the other way around.
Both scripts are to be called in the root of the mobile project. If you're going to use them in your own project please make sure the directories inside the scripts match your project.
Both scripts assume there are dev and translation branches and use them. 

Please make sure to install translation toolkit first: 
[http://translate-toolkit.readthedocs.org/en/latest/index.html](http://translate-toolkit.readthedocs.org/en/latest/index.html)

## json2po.sh:
Creates po files to be uploaded in weblate to translate, in case of update to the en.json file (in the dev branch) it uses previous revision of the translated files to create the new po files with the recent updates. The script accepts no argument.
### Usage:
* ./json2po.sh (Updates the translation branch with the updated po files)

## po2json.sh:
Converts po files to json files which are used in the application. It adds the phrases which don't exist in the current translation files from en.json unless it's called with a directory as destination (which is the case in the json2po.sh script).
### Usage:

Updates the dev branch:
* ./po2json.sh (Assumes that all translations are complete)
* ./po2json.sh pl,ru,vi (Assumes that translations for languages Polish, Russian and Vietnamese are complete respectively) 

Used in the json2po.sh script (copies files to the dst_folder):
* ./po2json.sh dst_folder (same as above)
* ./po2json.sh pl,ru,vi dst_folder (same as above)

## po2json.sh involved actions

### Updating the language files with latest translations
The process is a bit tricky because the po2json.sh script **does not** check the completed translations automatically and by updating the language files with incomplete translations the script replaces incomplete phrases with empty strings. Therefore you need to track the completeness of translations to make sure you are running the po2json.sh **only for completed languages** (see above).

## json2po.sh involved actions
If you need to run a po2json.sh action please make sure to do that **before** running json2po.sh tasks **not after** because by doing json2po.sh you are changing po files and therefore you are changing all or some of the translation files to be incomplete, and running po2json.sh for incomplete translations is not safe (see above). 
### Adding a new language
Adding a new language is as simple as copying en.json to the [short name of the new language].json, then commiting this change and running json2po.sh in the translation branch.

### Updating translation branch with recent changes in dev
You need to update the translation branch every time you make a change in the dev branch in order to deliver those changes to the translators to translate. This process is as simple as running json2po.sh in the translation branch. 
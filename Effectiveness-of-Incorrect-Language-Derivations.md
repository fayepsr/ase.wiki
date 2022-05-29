# Effectiveness of Incorrect Language Derivations
We could not find any concrete improvement in the effectiveness of BaseLearner in dealing with incorrect or incomplete language derivations. The deviations in highlighting between FormalModel and BaseLearner were not coherent enough to argue for any benefit for BaseLearner at this stage. We hope that with more online training of the models with the input requests, its effectiveness will improve. Moreover, we cannot conclude that users would want a syntactically incorrect code to be highlighted in a way which might make it difficult for those errors to stand out. Hence, at this stage, we cannot claim that the BaseLearner model is more effective in highlighting incorrect language derivations. We have attached HTML files of highlighted codes containing incorrect language derivations for analysis.

## Examples for the languages - 

### Java
https://github.com/fayepsr/ase/blob/main/wiki_images/Java-fileutils_error_FormalModel.html

https://github.com/fayepsr/ase/blob/main/wiki_images/Java-fileutils_error_baseLearner.html

### Python
https://github.com/fayepsr/ase/blob/main/wiki_images/Python-fingerping_error_BaseLearner.html

https://github.com/fayepsr/ase/blob/main/wiki_images/Python-fingerping_error_FormalModel.html

### Kotlin
https://github.com/fayepsr/ase/blob/main/wiki_images/Kotlin-build_gradle_error_FormalModel.html

https://github.com/fayepsr/ase/blob/main/wiki_images/Kotlin-built_gradle_error_BaseLearner.html



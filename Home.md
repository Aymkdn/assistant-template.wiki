# Créer son premier plugin

Voilà quelques étapes à suivre, pour les débutants.

1. Télécharger `assistant-template` : https://github.com/Aymkdn/assistant-template/archive/master.zip

2. Décompresser le dossier que vous venez de télécharger quelque part sur votre ordinateur

3. Renommer le dossier décompressé avec le nom de votre plugin (ici on dira `assistant-exemple`).
   On dira dans cet exemple que le chemin d'accès est alors : `C:\mes\dossiers\assistant-exemple\`

4. Dans ce dossier `assistant-exemple` vous devriez avoir les fichiers suivants :   
    * .gitignore
    * configuration.json
    * install_template.bat
    * LICENSE
    * package.json
    * README.md
    * template.js

5. Renommer le fichier `template.js` en `exemple.js` (donc le nom de votre plugin)

6. Éditer le fichier `package.json` pour les 3 mots `template` par `exemple` et on en profite pour y indiquer les bonnes informations

7. Renommer le fichier `install_template.bat` en `install_exemple.bat`, puis l'éditer pour remplacer le mot `template` par `exemple`

8. Le développement du plugin va se faire dans le fichier `exemple.js`, en commençant par renommer toutes les occurrences de `AssistantTemplate` en `AssistantExemple`, et on fait de même pour `assistant-template` qu'on remplace par `assistant-exemple`

9. On ajoute ensuite ce plugin dans `assistant-plugins` en se rendant dans le répertoire d'`assistant-plugins` et en tapant dans une console : 
     ```
     npm install C:\mes\dossiers\assistant-exemple\
      ```
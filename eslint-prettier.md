<a name="top"></a>
# Installation d'un formatter et d'un linter sur un projet React
### Table des matières
- [Installation de eslint](#installation-de-eslint)
  * [Vérification des erreurs](#verif_errors)
  * [Configuration de eslint](#configuration)
- [Installation de prettier](#installation-de-prettier)
  * [Formatage du code avec prettier](#formatage-du-code-avec-prettier)
- [Régler les conflits entre ESLint et Prettier](#fix_conflicts)
- [Ajouter un script dans le `package.json` :](#scripts)
## Installation de eslint
[Site officiel](https://eslint.org/)
> ESLint est un outil pour identifier et signaler les modèles trouvés dans le code ECMAScript/JavaScript, dans le but de rendre le code plus cohérent et d'éviter les bugs
```sh
npm install eslint --save-dev
```
Vous devez ensuite configurer un fichier de configuration, et le moyen le plus simple de le faire est d'utiliser l'indicateur --init:
```sh
npx eslint --init
```
Cela va créer un fichier de configuration _.eslintrc.json_  
`Pour demande à eslint d'ignorer certains fichiers, il faut créer un fichier .eslintignore à la racine du projet et y insérer les fichiers à ignorer`

<a name="verif_errors"></a>
### Vérification des erreurs
```sh
# Affichage des erreurs
npx eslint src

# Correction automatique des erreurs
npx eslint --fix src\
```
[⬆️ Haut de la page](#top)  

### Configuration de eslint
`Modification du parser par défaut`
```sh
# babel parser
npm i -D @babel/eslint-parser
```
`.eslintrc.json`
```json
{
    "env": {
        "browser": true,
        "es2021": true,
        "jest": true
    },
    "extends": [
        "plugin:react/recommended",
        "airbnb"
    ],
    "parserOptions": {
        "ecmaFeatures": {
            "jsx": true
        },
        "ecmaVersion": 12,
        "sourceType": "module"
    },
    "plugins": [
        "react"
    ],
    "rules": {
        "quotes": [
            "error",
            "single"
        ]
    }
}
```
[⬆️ Haut de la page](#top)  

## Installation de prettier
```sh
npm install --save-dev prettier
```
`Pour demande à prettier d'ignorer certains fichiers, il faut créer un fichier .prettierignore à la racine du projet et y insérer les fichiers à ignorer`

`.prettier.json`
```json
{
  "tabWidth": 2,
  "semi": true,
  "singleQuote": false,
  "trailingComma": "es5",
  "printWidth": 80
}
```
[⬆️ Haut de la page](#top)  

## Formatage du code avec prettier
```sh
prettier --write src
```

<a name="fix_conflicts"><a/>
## Régler les conflits entre ESLint et Prettier
Même avec la configuration effectuée via le `.prettierrc.json`, il reste des points sur lesquels ESLint et Prettier ne sont "pas d'accord". On va installer des modules permettant de les faire fonctionner de concert - voir [cet article](https://thomlom.dev/setup-eslint-prettier-react/), sous la section "Integrate Prettier with ESLint" :

```sh
npm install --save-dev eslint-config-prettier eslint-plugin-prettier
```

Ensuite, ajouter la ligne `"plugin:prettier/recommended"` dans la section `extends` du `.eslintrc.json`, qui doit maintenant ressembler à cela :

```json
    "extends": [
        "plugin:react/recommended",
        "standard",
        "plugin:prettier/recommended"
    ],
```

<a name="scripts"></a>
## Ajouter un script dans le `package.json` :

Sous la section `scripts` :
```json
  "lint": "eslint --fix src/",
  "format": "prettier --write src"
```
[⬆️ Haut de la page](#top)  
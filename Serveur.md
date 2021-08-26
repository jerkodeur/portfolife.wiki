# Serveur
L'application est connectée à un serveur écrit en node.js.
Pour effectuer des requêtes au serveur, il faut renseigner le port utilisé par le serveur.
Pour se faire j'utilise la librairie Axios qui va me permettre d'effectuer mes requêtes

`.env.local`  
Ce fichier est nécessaire pour indiquer à Axios le port utilisé par le serveur.  
On va se servir d'une variable d'environnement:
```env
REACT_APP_SERVER_URL = http://localhost:7500
```

`index.js`  
Au plus haut de l'application il faut indiquer à Axios le port à utiliser pour effectuer les requêtes:
```jsx
import axios from 'axios';
//
  ...
//
axios.defaults.baseURL = process.env.REACT_APP_SERVER_URL
```

> A noter qu'à l'installation d'une nouvelle application, React fourni par défaut la librairie qui va permettre de lire les variables d'environnement, à savoir __dotenv__.

## Effectuer une requête au serveur
Il n'y a plus qu'à indiquer à Axios la route à appeler, plus besoin d'indiquer le chemin complet
```jsx
import axios from 'axios';
//
  ...
//
Axios.get('/projects')
  .then(datas => console.log(datas.data))
  .catch(error => console.log('une erreur est survenue'))
```

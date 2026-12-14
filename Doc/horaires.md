# Page Horaires

Ici sera détaillé le fonctionnement de la page principale de Biloba (principale parce que sans elle l'app n'aurait aucun intérêt. Vous voulez une app d'horaires de transports qui ne vous donne pas d'horaires ? Moi non plus.)

Je vais parler ici uniquement du code JS car c'est le moteur de la page. Je ferais réference à de l'HTML et à du CSS mais uniquement lorsque c'est nécessaire.

Dernière modification de la page le **14 décembre 2026**

## 1ère partie : initialisation et autres fonctions

Voici le code :

```js
const urlParams = new URLSearchParams(window.location.search);
    const arretcible = urlParams.get('arret');
    const arretalt = urlParams.get('arretalt');
    const ligne = urlParams.get('ligne');
    const dest = urlParams.get('dest');
    const provenance = urlParams.get("provenance");
    const bar = document.querySelector(".insert");
    const conteneur = document.querySelector("#temps-reel");
  const titre = document.querySelector('.titre');
  const pagetitre = document.querySelector('title');
  const boutons = document.querySelector('.buttonbar');
  let son = false
  let ttscache = []
    let trajets = {};
    let isRunning;
    let lon_arret;
    let lat_arret;
    let fav_arret = JSON.parse(localStorage.getItem('fav_arrets')) || [];
    const nombre_horaire = JSON.parse(localStorage.getItem('biloba_param_nombre_horaire')) || 3;
  
  
  
    const type_arret = async () => {
      const infosjson = await fetch('./infos_arrets.json')
                .then(response => {
                    if (!response.ok) {
                        throw new Error(`HTTP error! Status: ${response.status}`);
                    }
                    return response.json();  
                })
                .then()  
                .catch(error => console.error('Failed to fetch data:', error)); 
  
                const infos_arret = infosjson.find(a => a.nom_arret === arretcible) || "undef"
                let type = []
   
                if (infos_arret.isGare) {type.push("gare")}
                return type || "undef"
  
    }
    const infos_arret = async () => {
      const infosjson = await fetch('./infos_arrets.json')
                .then(response => {
                    if (!response.ok) {
                        throw new Error(`HTTP error! Status: ${response.status}`);
                    }
                    return response.json();  
                })
                .then()  
                .catch(error => console.error('Failed to fetch data:', error)); 
  
                const infos_arret = infosjson.find(a => a.nom_arret === arretcible) || {}
                return infos_arret
  
    }
    const id_gare = async () => {
      const infosjson = await fetch('./infos_arrets.json')
                .then(response => {
                    if (!response.ok) {
                        throw new Error(`HTTP error! Status: ${response.status}`);
                    }
                    return response.json();  
                })
                .then()  
                .catch(error => console.error('Failed to fetch data:', error)); 
  
                const infos_arret = infosjson.find(a => a.nom_arret === arretcible) || "undef"
                return infos_arret.uic || "undef"
  
    }
    const nom_gare = async () => {
      const infosjson = await fetch('./infos_arrets.json')
                .then(response => {
                    if (!response.ok) {
                        throw new Error(`HTTP error! Status: ${response.status}`);
                    }
                    return response.json();  
                })
                .then()  
                .catch(error => console.error('Failed to fetch data:', error)); 
  
                const infos_arret = infosjson.find(a => a.nom_arret === arretcible) || "undef"
                return infos_arret.nom_sncf || "undef"
  
    }
```

Commençons par les déclarations de variables.

`const urlParams = new URLSearchParams(window.location.search);` permet d'initialiser une librairie intégrée permettant d'accéder à des arguments dans l'url (ex. `horaires.html?arret=Gare Viotte`)

La syntaxe des arguments est la suivante :

- `?` termine l'url et commence les arguments
- `arret=` l'argument s'appelle "arret"
- `Gare Viotte` la valeur de l'argument "arret"
  Ensuite plus qu'à déclarer les arguments souhaités pour obtenir la valeur

Et c'est exactement ce que font les lignes suivantes

```js
const arretcible = urlParams.get('arret');
    const arretalt = urlParams.get('arretalt');
    const ligne = urlParams.get('ligne');
    const dest = urlParams.get('dest');
    const provenance = urlParams.get("provenance");
```

Ces lignes permettent de déclarer chaque argument et assigne leur valeur à une variable

L'argument `arret` va dans la variable `arretcible`, l'argument `arretalt` va dans `arretalt` etc...

Ce que ca permet de faire est donc d' "envoyer" des données depuis une page précedente pour les faire parvenir à la page actuelle. Ces données sont envoyées avec le protocole GET, qui met tout dans l'url. Un autre protocole qui aurait pu être utilisé est le POST, mais il requiert que la page fonctionne avec un backend, ce qui n'est pas le cas. (POST envoie les données au serveur pour que lui les traîte alors que GET les envoie à la page suivante.)

Attention cepandant à bien utiliser GET et POST pour les bonnes choses.

GET est utile si les données ne nécessites pas de sécurités supplémentaires, mais il est à **ABSOLUMENT EVITER** pour des données sensibles tels que des identifiants ou des mots de passe.

Privilegiez POST pour ce type de données (car c'est chiffré dans la requête HTTPS alors que GET non)
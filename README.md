# Bip Bip — limitations de vitesse de la France

Fichiers téléchargés automatiquement par l'appli Android **Bip Bip** (aide à la conduite) : les limitations de vitesse de toute la France, préparées chaque mois (vers le 2) à partir de l'extrait OpenStreetMap de [Geofabrik](https://download.geofabrik.de/europe/france.html).

Chaque « release » `limitations-AAMMJJ` contient :

- `france-AAMMJJ.bipbip` : le paquet complet (environ 280 Mo) ;
- `france-maj-AAMMJJ-AAMMJJ.bipbip` : la mise à jour depuis le mois précédent (environ 100 Mo), quand il y en a une ;
- `fiche.json` : dates des données, date de base de la mise à jour, tailles et empreintes SHA-256.

L'appli lit `https://github.com/lobo57870-a11y/bipbip-limitations/releases/latest/download/fiche.json`, choisit la mise à jour si elle va avec ses données, sinon le paquet complet, et vérifie l'empreinte avant l'import.

Aucune position de radar ne figure dans ces fichiers : seulement des routes et leurs limitations.

## Licence

Données © les contributeurs d'OpenStreetMap, disponibles sous la licence [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Voir https://www.openstreetmap.org/copyright.

Ces paquets sont une base de données dérivée d'OpenStreetMap ; ils sont publiés sous la même licence ODbL.

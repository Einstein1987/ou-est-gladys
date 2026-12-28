# Où est Gladys ? Quiz & Drone

Jeu de révision de physique-chimie pour la 5e (électricité) : des questions pour recharger la batterie d'un drone, puis la recherche de Gladys au-dessus de la ville.

## Modifier le jeu

Tout est dans `index.html` :

- **Questions, titres et récits** : tableau `MISSIONS`, en haut du script. Une ligne = question, bonne réponse, deux mauvaises réponses, phrase à retenir, schéma facultatif.
- **Batterie, vitesse et points** : `REGLAGES`.
- **Taille des villes et déplacements de Gladys** : `VILLES`.
- **Histoire de départ** : `HISTOIRE`.
- **Classement partagé** : `CLASSEMENT_URL`, adresse du script Google. Vide = classement masqué.

## Autres fichiers

| Fichier | Rôle |
| --- | --- |
| `manifest.json` | Nom, icônes et couleurs de l'application |
| `sw.js` | Jeu hors connexion |
| `confidentialite.html` | Politique de confidentialité |
| `icones/` | Logo et captures |
| `polices/` | Licences (OFL) des polices Figtree et Lilita One, qui sont incluses dans `index.html` |

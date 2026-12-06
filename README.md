# N’oublions pas ! · Atelier élèves

L’atelier comporte une seule page commune, [`index.html`](index.html). Les six onglets reprennent la navigation de « N’oublions pas ! ». Choisissez la rubrique correspondant au sujet attribué par votre professeur.

1. Ouvrez la dernière version de la page et transmettez son code à GPT Pro, avec le journal de passation fourni par votre professeur.
2. Demandez à l’IA de préparer uniquement le bloc qui correspond à votre sujet. Relisez le texte, vérifiez vos sources et testez la page dans votre navigateur.
3. Avant d’enregistrer sur GitHub, rouvrez la version la plus récente de `index.html` et ajoutez uniquement votre bloc. Si un autre groupe modifie la page au même moment, attendez qu’il ait enregistré son travail. Si deux groupes travaillent dans le même onglet, ajoutez chacun votre bloc sous un titre distinct.

Avant d’enregistrer, vérifiez la dernière version GitHub et prévenez l’autre groupe si vous modifiez la même page. Votre IA peut préparer un message de passation pour le [journal partagé](JOURNAL.md) si une modification doit être coordonnée.

## Demande à copier dans GPT Pro

> Voici le fichier HTML de l’atelier. Notre onglet est ___ et notre sujet est ___. Prépare le bloc HTML à insérer dans cet onglet à partir des informations que nous te donnons. Indique exactement où le coller. Conserve les onglets et le travail déjà saisi. Ajoute les références disponibles et signale les informations à vérifier. Propose un message de commit court au format `IA-1 | Rubrique : changement apporté` ou `IA-2 | Rubrique : changement apporté`. Je le copierai au moment d’enregistrer.

Travaillez uniquement dans le dépôt d’atelier. Toute demande d’accès au site officiel est à adresser à votre professeur. Le dépôt d’atelier est public. Déposez dans le Drive de classe les documents de travail dont la diffusion n’a pas été autorisée.

## Suivi automatique

Après chaque envoi sur `main`, [Actions → Récapitulatif de l’atelier](../../actions/workflows/recap-atelier.yml) récapitule chaque commit avec son intitulé, son lien et les fichiers modifiés. Utilisez le message préparé par votre IA quand vous enregistrez. Les élèves peuvent continuer leur travail après le commit. Les captures utiles au film vont dans le Drive de classe.

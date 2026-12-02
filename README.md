# Plurivue — données et installateur

Plurivue est une application Windows de synthèse d'actualité neutre et sourcée. Elle propose cinq éditions : Belgique, France, Luxembourg, Europe et Monde. À partir du samedi 5 décembre 2026, chaque édition paraît une seule fois par semaine, le samedi matin (heure de Bruxelles). Chaque édition a aussi une rétrospective sur 100 ans (1926–2025).

## Télécharger Plurivue

- [Dernière version, 1.2.5 (page de release)](https://github.com/Mr-Aurevo-X/plurivue-data/releases/tag/v1.2.5)
- [Installateur Windows x64, version 1.2.5](https://github.com/Mr-Aurevo-X/plurivue-data/releases/download/v1.2.5/Plurivue_1.2.5_x64-setup.exe)

Configuration requise : Windows 10 ou 11, 64 bits. Une fois installée, l'application se met à jour d'elle-même.

Horaires de publication, heure de Bruxelles, à partir du samedi 5 décembre 2026 : une seule édition par semaine, le samedi matin. Belgique (`data/be`) à 07h00, France (`data/fr`) à 07h05, Luxembourg (`data/lu`) à 07h10, Europe (`data/eu`) à 07h15, Monde (`data/world`) à 07h20. Ce rythme remplace l'ancien : Belgique, France et Luxembourg chaque soir, Europe et Monde tous les cinq jours ou une fois par semaine.

## Contenu du dépôt

Dépôt public. Il contient les éditions publiées et les installateurs Windows. Le code de l'application n'est pas ici.

Aucun jeton n'est nécessaire pour lire ces fichiers.

## Manifeste

`manifest.json` à la racine décrit les cinq éditions. L'application lit ce fichier et n'a pas les nouveaux chemins en dur. Sans manifeste, elle relit encore les anciens chemins `data/editions/<périmètre>/`.

```json
{
  "schema_version": "1",
  "editions": [
    {
      "id": "be",
      "cadence": "weekly",
      "update_time": "07:00",
      "latest": "data/be/latest.json",
      "editions": "data/be/editions/",
      "retrospectives": "data/be/retrospectives/",
      "almanac": "data/be/almanac/births/"
    }
  ]
}
```

`cadence` vaut `weekly` pour `be`, `fr`, `lu`, `eu` et `world`. L'application n'accepte que `daily` ou `weekly` sur ce champ.

`update_time` est une heure `HH:MM` de Bruxelles sur chaque édition : `"07:00"` (Belgique), `"07:05"` (France), `"07:10"` (Luxembourg), `"07:15"` (Europe), `"07:20"` (Monde). Les versions avant 1.2.2 ignorent ce champ. 1.2.2 l'affiche dans Paramètres. S'il manque ou s'il est illisible, l'application garde `config/schedules.yaml` et charge quand même le manifeste. Le schéma lu par l'application n'a pas de champ pour le jour : le samedi est le jour de publication, il n'est pas écrit dans le manifeste.

## Un dossier par édition

`data/<id>/` contient :

- `latest.json` — l'édition courante, le document complet (schéma d'édition, `schema_version` `"2"`), pas un pointeur
- `editions/` — `AAAA-MM-JJ.json` pour un jour, `AAAA-Www.json` pour une semaine
- `retrospectives/` — `index.json` et `AAAA.json`
- `almanac/births/` — `MM-JJ.json`, s'il y a un almanach

Les identifiants sont `be`, `fr`, `lu`, `eu`, `world`.

Pour déplacer les fichiers déjà publiés : `node scripts/migrate-data-layout.mjs /chemin/vers/plurivue-data` depuis le dépôt de l'application. Le script fait des `git mv` et écrit le manifeste. Il ne supprime rien.

## Ancien rangement

Encore lu si le nouveau fichier répond 404 :

- `data/editions/<périmètre>/latest.json`
- `data/editions/<périmètre>/<fichier>.json`
- `data/retrospectives/<périmètre>/`
- `data/almanac/births/<MM-JJ>.json` pour la Belgique, `data/almanac/<périmètre>/births/<MM-JJ>.json` pour les autres

## Rétrospective

- `data/<id>/retrospectives/<AAAA>.json`

## Glossaire

- `data/glossary/<périmètre>.json`

## Anniversaire

L'application ne transmet jamais la date de naissance. Elle demande seulement le jour de l'année.

Événements : les moments des rétrospectives dont la date tombe ce mois-jour. L'index `data/retrospectives/<périmètre>/index.json` (`be`, `eu`, `world`) fait foi, y compris pour 1966. Sans index, l'application ne tente qu'une fenêtre récente, depuis 2020. Avant 1993, l'Europe s'affiche comme « Communautés européennes ».

Personnes nées ce jour-là :

- `data/<id>/almanac/births/<MM-JJ>.json`
- contrat : `schema/almanac.schema.json` dans le dépôt de l'application

Champs d'une personne : `id`, `name`, `year`, `country` (code à deux lettres), `domain`, `summary`, `source` (`label`, `url` en https). `image` est déprécié et ignoré : `null`, omis, ou l'ancien objet `{url, credit, source_url}` laisse le fichier valide, et aucune photo n'est affichée. Les personnes dont le pays est `be` sont montrées d'abord, puis les pays européens, puis les autres. Un fichier absent n'est pas une erreur : l'écran dit simplement qu'aucune biographie n'est publiée.

## Installateur

Les fichiers de l'application ne sont pas dans l'arbre git. Ils sont sur les [releases](https://github.com/Mr-Aurevo-X/plurivue-data/releases) :

- l'installateur Windows (`.exe`)
- `latest.json`, le manifeste de mise à jour

Première installation : télécharger l'installateur de la release la plus récente, puis l'ouvrir. Les mises à jour suivantes se font dans l'application.

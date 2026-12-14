# Activité 2 — Réécrire une application en agent

**Binôme :** NOM Prénom / NOM Prénom
**Application choisie :** … (BiblioTech, PlaylistApp, Pronote, application de stage…)

Durée : 1 h 30. Deux pages maximum. Complétez ce fichier dans **votre copie** du dépôt, puis faites un commit.

## 1. Cartographier l'existant

| Tâche de l'utilisateur | Nombre d'écrans | Nombre de clics |
| --- | --- | --- |
| | | |
| | | |
| | | |
| | | |
| | | |

## 2. Formuler les intentions

La phrase que l'utilisateur dirait à un agent, sans « cliquer », « menu » ni « onglet ».

| Tâche | Intention en langage naturel |
| --- | --- |
| | |
| | |
| | |
| | |
| | |

## 3. Définir les outils MCP

| Nom de l'outil | Description (lue par le modèle) | Paramètres et types |
| --- | --- | --- |
| | | |
| | | |
| | | |

Définition JSON complète d'au moins deux outils (modèle : partie 2.2 du cours).

```json
{
  "name": "",
  "description": "",
  "input_schema": {
    "type": "object",
    "properties": {},
    "required": []
  }
}
```

```json
{
  "name": "",
  "description": "",
  "input_schema": {
    "type": "object",
    "properties": {},
    "required": []
  }
}
```

## 4. Fixer le niveau d'autonomie

Niveaux : 1 Suggère · 2 Prépare · 3 Agit sous contrôle · 4 Agit seul (partie 5.2 du cours).

| Outil | Niveau | Justification (coût d'une erreur, réversibilité) |
| --- | --- | --- |
| | | |
| | | |
| | | |

## 5. Analyser les risques (deux outils)

| Outil | Scénario d'attaque (tableau 5.4 du cours) | Parade |
| --- | --- | --- |
| | | |
| | | |

## 6. Conclure

**Ce que l'agent rend inutile dans l'application :**

…

**Ce qui reste indispensable :**

…

## Auto-évaluation

| Critère | Atteint si… | Oui / Non |
| --- | --- | --- |
| Intentions | Phrases naturelles, sans vocabulaire d'interface | |
| Outils | Noms explicites, descriptions claires, paramètres typés, outils métier plutôt qu'accès brut | |
| Autonomie | Toute action irréversible au niveau 1 ou 2, avec justification | |
| Sécurité | Scénarios réalistes, parades concrètes (moindre privilège, validation, journalisation) | |
| Conclusion | Distingue ce qui disparaît (interface, parcours) de ce qui reste (données, règles, traçabilité) | |

# Catalogue de modèles LOXIS

Publications JSON pour OpenAI, Anthropic, Gemini et Mistral. LOXIS lit le manifeste et le bundle compatible au même commit GitHub, vérifie leur intégrité puis valide toutes les corrections avant une installation atomique. Aucun jeton GitHub n’est nécessaire.

## Maintenance

Les corrections utilisent le format JSON LOXIS existant. Une publication regroupe la chaîne complète pour chaque empreinte de catalogue embarqué compatible. Les historiques publiés sont immuables : ajouter une correction, ne pas réécrire les précédentes.

La validation complète et la génération s’effectuent avec les outils du dépôt LOXIS privé. Ce dépôt public ne contient pas le code interne du validateur. Une publication doit être validée depuis LOXIS avant fusion ; aucune CI publique n’est encore installée.

Demande type : « Depuis le dépôt LOXIS, prépare et valide une correction JSON pour le modèle X du fournisseur Y, puis publie le manifeste et son bundle dans macmalon/loxis-model-catalog. »

Le manifeste doit avancer son numéro de publication. Chaque piste fixe une empreinte de base, un schéma, une révision cible, un chemin de bundle, sa taille et son SHA-256. Ne publier ni configuration utilisateur, ni clés API, ni modèles fictifs de test.

## Première publication

Publication 1 : chaîne de corrections vide, catalogue embarqué inchangé. Les nouveaux modèles apparaîtront après publication de corrections valides. LOXIS vérifie quotidiennement et réessaie avec temporisation après un échec. L’interface et les notifications sont une phase ultérieure.

La confiance éditoriale repose sur ce dépôt public ; HTTPS et SHA-256 ne constituent pas une signature indépendante.

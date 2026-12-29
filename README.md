# Explorateur d'écran aux flèches, pour NVDA

Une extension NVDA pour parcourir avec les flèches les éléments visibles d'une application, même peu accessible, et cliquer dessus. Les zones vides sont sautées.

Par Exatropic.

## Télécharger

[Télécharger l'extension : ecranFleches.nvda-addon](https://github.com/exatropix/ecran-fleches-nvda/releases/latest/download/ecranFleches.nvda-addon)

Il faut NVDA 2026.1 ou plus récent. Ouvrez le fichier téléchargé, acceptez l'installation, puis le redémarrage de NVDA.

## Utilisation

1. Dans l'application voulue, appuyez sur NVDA+Maj+Entrée. NVDA annonce le nombre d'éléments trouvés, puis l'élément de départ.
2. Déplacez-vous avec les flèches.
3. Appuyez sur NVDA+Entrée pour cliquer. L'exploration se ferme et l'application retrouve ses touches.

Si vous relancez l'exploration dans la même fenêtre, elle reprend à l'endroit du dernier clic.

## Touches pendant l'exploration

- Flèches : élément voisin dans cette direction.
- NVDA+Entrée : cliquer et quitter l'exploration. Si l'élément ne semble pas cliquable, NVDA le dit ; un double appui rapide clique quand même.
- Page suivante et Page précédente : élément suivant ou précédent, dans l'ordre de lecture.
- Début et Fin : premier et dernier élément.
- F5 : analyser à nouveau la fenêtre.
- Maj+F5 : ajouter les textes lus par la reconnaissance de texte de Windows.
- Échap : quitter.

Les deux touches Entrée conviennent, la principale et celle du pavé numérique.

## Applications très peu accessibles

Quand l'application fournit moins de cinq éléments nommés, la reconnaissance de texte de Windows se lance automatiquement. Les textes trouvés deviennent cliquables, ou servent de nom aux boutons sans étiquette.

## Limites

- La reconnaissance de texte ne fonctionne pas quand le rideau d'écran est actif, et ne reconnaît pas les icônes sans texte.
- Pendant l'exploration, les flèches ne déplacent pas le curseur dans les champs de texte.
- Quand un menu est ouvert, les flèches y fonctionnent normalement.

## Code source

L'extension est écrite en Python. Son code est dans le fichier `.nvda-addon`, qui est une archive zip.

## **5️⃣ spec.md (généré avec IA)**

```markdown
# Mini Todo App - Spécifications Techniques

## Composants principaux
- **Input Field** : champ pour saisir une nouvelle tâche.
- **Add Button** : bouton pour ajouter la tâche à la liste.
- **Task List** : liste affichant toutes les tâches.
- **Delete Button** : bouton pour supprimer une tâche individuelle.
- **Complete Toggle** : clic sur une tâche pour la marquer comme terminée.

## Fonctionnalités
1. Ajouter une tâche via le bouton ou la touche Entrée.
2. Supprimer une tâche en cliquant sur "Supprimer".
3. Marquer une tâche comme terminée en cliquant dessus.
4. Design responsive et lisible sur mobile et desktop.

## Structure HTML
- `div.container` : conteneur principal
- `input#taskInput` et `button#addBtn` : zone d’ajout
- `ul#taskList` : liste des tâches
- `li` : chaque tâche avec bouton de suppression

## Styles CSS
- Couleurs, padding, bordures arrondies
- Hover sur boutons
- Texte barré pour tâches terminées

## Logique JavaScript
- Ajout dynamique de tâches
- Suppression dynamique
- Toggle completion
- Gestion des événements click et Enter

# Fonctions de l'application (et versions les ayant embarquées)

## Statuts de l'incident
- sévérité : bloquant,majeur... (V-00.00.01)
- urgence : immédiat,urgent... (V-00.00.01)
- statut : nouveau,validé... (V-00.00.02)

## Champs de l'incident
- titre/résumé : conformément à l'ISTQB (V-00.00.01)
- description : tout ce qui serait utile et non récupéré des autres outils (V-00.00.01)

## Recherche d'incident
- recherche par identifiant (V-00.00.01)
- recherche avancée : filtres et tri successifs (V-00.00.02)
- recherches personnalisées sauvegardées : fichier de paramétrage (V.01.01.00)

## Liste des incidents
- liste de tous les incidents (V-00.00.01)
- pagination (V-01.00.01)
- export excel (V.01.01.00)

## Gestion des incidents
- Créer un incident (V-00.00.01)
- Modifier un incident (V-00.00.01)
- Supprimer un incident (V-00.00.01)
- Visualiser un incident (V-00.00.01)

## Gestion des accès
- Gérable par .htaccess .htpasswd (V-00.00.01)
 - Isolement des simples pages de visualisation pour le htaccess
- Gérable par n'importe quel script de gestion des droits : une méthode=un niveau de droit (V-00.00.01)
- inclusion de oauth dans le vendor de composer pour les accès par REST
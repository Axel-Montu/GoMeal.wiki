# Itinéraire — où vit la position de départ, et qui calcule le trajet

Décision d'architecture pour l'US #25. Prise le 27/08/2026 avec l'équipe.

## Le problème

Pour tracer un itinéraire il faut deux points. Celui d'arrivée est en base :
chaque restaurant porte sa latitude et sa longitude, remplies par Google Places.
Celui de départ, non : il vient du navigateur, au moment où l'utilisateur clique
sur « J'y vais ».

## Ce qu'on retient

**La position de départ vit dans la session, pas en base.** La session, c'est la
mémoire courte du site pour un visiteur donné : elle voyage dans un cookie
chiffré, survit au passage d'une page à l'autre, et disparaît quand
l'utilisateur ferme son navigateur. Exactement la durée de vie d'une position
GPS utile — elle est fausse trente secondes plus tard, dès qu'il marche.

**Le trajet est calculé par le serveur, pas par le navigateur.** Le serveur
interroge OpenRouteService, reçoit la distance, la durée et le tracé, puis rend
la page. Le navigateur ne fait que dessiner.

**La position ne passe jamais dans l'adresse de la page.** Elle voyage dans le
corps de la requête. Une position GPS en adresse web finirait dans l'historique
du navigateur et dans les journaux du serveur.

## On part du Stimulus déjà écrit

Le contrôleur `geolocation_controller.js` est sur `main` et porte déjà
l'essentiel : la demande de position au navigateur, les options haute précision,
et le branchement succès / erreur.

Baptiste y a laissé, **en commentaire, prêt à être décommenté**, l'envoi de la
position au serveur. C'est ce chemin qu'on suit : on finit ce contrôleur, on
n'en écrit pas un nouveau.

Ce qui reste à faire dedans :

| Aujourd'hui | Ce qu'on en fait |
|---|---|
| `success()` s'arrête sur un `console.log` | on décommente l'envoi au serveur |
| l'adresse d'envoi est déclarée mais jamais remplie | la vue la lui donne |
| `error()` écrit dans la console | l'utilisateur doit voir le message |

## Le parcours, de bout en bout

```mermaid
sequenceDiagram
    participant N as Navigateur
    participant R as Rails
    participant S as Session
    participant O as OpenRouteService

    N->>N: Clic sur J'y vais
    N->>N: Demande sa position au navigateur
    N->>R: Envoie la position dans le corps de la requête
    R->>S: Range le point de départ
    R-->>N: Répond avec l'adresse de la page
    N->>R: Va chercher la page d'itinéraire
    R->>S: Relit le point de départ
    R->>O: Demande le trajet à pied
    O-->>R: Distance, durée, tracé
    R-->>N: La page, avec le tracé dedans
    N->>N: MapLibre dessine la carte
```

Trois échanges, mais **un seul chargement perçu** : entre le clic et la carte,
l'utilisateur ne voit qu'une attente.

## Pourquoi le serveur calcule, et pas le navigateur

Le raccourci tentant serait de tout faire côté navigateur : il connaît déjà la
position, il pourrait appeler l'API lui-même et dessiner dans la foulée.

1. **La durée du trajet ne sert pas qu'à la carte.** L'écran de confirmation
   (#29) affiche le temps de marche aller et retour ; le classement des
   restaurants (#39) utilise la distance. Ces deux-là tournent sur le serveur.
2. **Un chiffre calculé à deux endroits devient deux chiffres.** Le navigateur et
   le serveur peuvent obtenir des réponses différentes — et l'utilisateur voit
   deux durées selon l'écran.
3. **Un appel serveur se teste.** On simule la réponse de l'API dans un test
   automatique. Un appel fait dans le navigateur exige de piloter un vrai
   navigateur.

Et la clé de l'API ne quitte jamais le serveur : elle n'apparaît dans aucune
page, personne ne peut la lire dans le code source affiché par le navigateur.

## Ce que ça change pour l'US #25

| | |
|---|---|
| Base de données | **rien** — aucune migration, aucune colonne |
| Routes | une ressource `itinerary` imbriquée dans `go_meal_matches` |
| Contrôleur Rails | un contrôleur dédié : il range la position, puis affiche |
| Stimulus | on finit `geolocation_controller.js`, on n'en crée pas |
| Vue | l'écran d'itinéraire, avec la carte et le bandeau |
| Clé API | `ORS_API_KEY` dans `.env` — une par personne |

## Ce que ça coûte, et quand on en changera

**Deux onglets ouverts sur deux restaurants différents** : la session ne retient
qu'une position, la seconde écrase la première. Cas rare sur une application de
pause déjeuner ; c'est le vrai prix de ce choix.

**Le jour où on voudra savoir d'où partent les gens**, il faudra bien enregistrer
quelque chose. Ce jour-là, deux colonnes et deux lignes de migration — le reste
du parcours ne bouge pas.

C'est le principe qui a guidé la décision : **on ne stocke rien tant que
personne ne le relit.**

*v03 — 28/08/2026*

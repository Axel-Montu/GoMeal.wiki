en date du 28.8.26

Une fenêtre privée ne réinitialise pas l'autorisation de localisation

Symptôme. On veut tester le cas « l'utilisateur refuse sa position ». On
ouvre une fenêtre privée, et le navigateur donne quand même la position.

Cause. L'autorisation est retenue par le navigateur au-delà de la session,
y compris en navigation privée.

Comment tester le refus, pour de vrai :

Chrome, sans toucher aux réglages — ⌥⌘I, puis ⌘⇧P, tape Show Sensors.
Dans Location, choisis Location unavailable. Retour à No override en un
clic. Le même panneau permet aussi de se placer ailleurs, pour vérifier un
trajet long sans bouger.

Chrome, vrai refus — le cadenas dans la barre d'adresse → Localisation →
Bloquer.

Safari — Réglages → Sites web → Localisation → localhost → Refuser.
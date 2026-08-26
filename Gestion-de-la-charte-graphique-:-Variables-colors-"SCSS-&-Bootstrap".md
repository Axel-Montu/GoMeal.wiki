**Bonnes pratiques pour utiliser les « variables colors » :**

Règle générale : une seule source de vérité pour toute la charte graphique 
=> Les couleurs globales sont déclarées dans :  `app/assets/stylesheets/config/_colors.scss` ,  👍 

```css
$primary: #ef7308;
$secondary: #173f25;
$background: #fbfaf7;
$light-green: #edf5ef;
$text: #2c2928;
$light-text: #747b77;
$white: #ffffff;
```

Ensuite, dans les fichiers SCSS, utiliser les variables et non les codes hexadécimaux :
```css
.card {
  background: $background;
  color: $text;
  border-color: $primary;
}
```

**A éviter**
Ne pas écrire directement #ef7308 dans les composants. 
Ne pas créer une nouvelle couleur sans l’ajouter dans _colors.scss. 
Ne pas remplacer les couleurs Bootstrap/Wagon encore utilisées tant qu’on n’a pas vérifié leurs dépendances. 
Garder des noms sémantiques cohérents : $primary, $secondary, $text, etc. 

- Couleurs navbar wagon — à supprimer à terme :
Ces variables peuvent encore être utilisées par certains composants/templates Le Wagon. Ne pas les utiliser pour les nouveaux développements.
// Legacy Le Wagon colors — à supprimer plus tard
```css
$red: #FD1015;
$blue: #0D6EFD;
$yellow: #FFC65A;
$gray: #0E0000;
$light-gray: #F4F4F4;
```

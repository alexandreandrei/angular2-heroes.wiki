## Observations sur la syntaxe

```
<li *ngFor="let hero of heroes"
  [class.selected]="hero === selectedHero"
  (click)="onSelect(hero)">
```

- `*` devant `ngFor` : [[What is the meaning of * in *ngFor in angular2?|http://stackoverflow.com/questions/35498498/what-is-the-meaning-of-in-ngfor-in-angular2]]
- `class.selected` est entre crochets `[` et `]` : property binding
- `click` est entouré de parenthèses `(` et `)` : event binding

Ressources :
* [[Angular 2 Template Syntax Demystified - Part 1|http://blog.thoughtram.io/angular/2015/08/11/angular-2-template-syntax-demystified-part-1.html]]

## Environnement de travail

#### Installation outils

* atom (atom.io)
* git tig vim

#### Modifier la taille de la police de l'UI Atom

Créer un fichier `~/.atom/styles.less` avec le contenu suivant :

#### Cacher les fichiers ".gitignore"

Les fichiers ".gitignore" sont grisés par défaut. Pour les ignorer :

- Edit > Preferences
- Packages, rechercher "Tree View", sélectionner les "Settings" du package
- Cocher "Hide Ignored Names"

Source : [[https://discuss.atom.io/t/ignored-names-still-show-in-tree-view/219]]

```
@font-size: 18px;
html, body, .tree-view, .tab-bar .tab {
  font-size: @font-size;
}
```
Référence :
* [[Anyway to change UI/tab/tree view font size ?|https://github.com/atom/atom/issues/2530]]

## Problèmes rencontrés

* [[Typescript, confusing “duplicate identifier” error message|http://stackoverflow.com/questions/31322525/typescript-confusing-duplicate-identifier-error-message]] : plusieurs messages de "duplicate identifier" lors de la compilation tsc
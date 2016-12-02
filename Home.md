#### Observations sur la syntaxe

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

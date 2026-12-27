## Quoi
<!-- Ce que fait la PR, en 2 lignes max. Lien vers le post du forum #inventaire-features. -->

## Comment tester
1.

## Checklist
- [ ] `dart format` et `flutter analyze` sans erreur
- [ ] Tests ajoutés ou mis à jour
- [ ] `presentation/` n'importe jamais `data/`
- [ ] Captures d'écran si l'interface change

## Sécurité (obligatoire, même si le code vient d'une IA)
- [ ] **Secrets** : aucune clé, aucun token ni mot de passe dans le code ou la config. Rien de secret dans l'app (tout ce qui est dans l'APK, `--dart-define` compris, peut être extrait)
- [ ] **Autorisations** : chaque action vérifie qui a le droit de la faire (côté serveur, pas seulement dans l'UI)
- [ ] **Entrées** : toute donnée venant de l'utilisateur ou du réseau est validée avant usage
- [ ] **Dépendances** : chaque nouveau paquet est vérifié sur pub.dev ou Packagist (il existe, éditeur identifié, dépôt source, maintenu) et justifié ci-dessous

Nouvelles dépendances et justification :
<!-- "aucune" si rien n'a été ajouté -->

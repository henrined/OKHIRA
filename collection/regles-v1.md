# Doctrine éditoriale — version 1

Statut : version 1, décisions fixées le 2026-12-06. Toute modification passe par le journal des défauts (R-002) et incrémente la version.

Fichier : `doctrine/regles.md`. Seule source de vérité des règles. Aucun prompt ne remplace ce fichier.

## Mode d'emploi

Chaque règle a un identifiant, un énoncé d'une ligne, un type de contrôle et une source.

Types de contrôle :

- **[AUTO]** : un script (`scripts/lint_*.py`) lit les sources et bloque le build en cas d'erreur.
- **[BUILD]** : la chaîne de compilation détecte la violation (log, échec de cellule, validateur).
- **[AGY]** : jugement confié à l'agent. Il doit fournir une preuve (fichier:ligne et sortie de commande). Sans preuve, le résultat est rejeté.
- **[HUMAIN]** : relecture avec checklist, par l'auteur.

Sources : **CMOS** = Chicago Manual of Style (principes reformulés, jamais recopiés), **ISO nnn** = norme citée, **MAISON** = décision de la collection, **FR** = usages typographiques français.

Fichiers compagnons : `doctrine/interdits.txt`, `doctrine/abreviations.txt`, `doctrine/unites.yml`, `config/palette.yml` (fournis) et `doctrine/journal-defauts.md` (à créer, vide au départ).

---

## A. Gouvernance du système

- **R-001** [AUTO] Toute règle porte un identifiant, un type de contrôle et une source. Une règle sans méthode de contrôle est refusée. — MAISON
- **R-002** [HUMAIN] Tout défaut constaté est d'abord consigné dans `doctrine/journal-defauts.md`, puis traduit en règle ou en test, et seulement ensuite corrigé dans le texte. — MAISON
- **R-003** [BUILD] Le PDF n'est produit que si tous les contrôles [AUTO] et [BUILD] passent sans erreur. — MAISON
- **R-004** [HUMAIN] Fin de séance = commit et push vers le dépôt distant privé. Aucune version de référence n'existe hors du dépôt. — MAISON
- **R-005** [AGY] Toute affirmation de l'agent sur le contenu d'un fichier cite fichier:ligne et la sortie de la commande utilisée. Les normes ne sont jamais copiées dans le dépôt : seules des règles reformulées y figurent. — MAISON

## B. Source et chaîne de build

- **R-006** [BUILD] Une seule source par chapitre : un fichier Markdown dans `tomes/tome-NN/`. Aucun PDF ni document bureautique n'est édité à la main. — MAISON
- **R-007** [BUILD] Build reproductible : une commande unique, versions des outils, de Python et des bibliothèques figées, graine aléatoire fixée. Deux builds successifs donnent les mêmes sorties. — MAISON
- **R-008** [BUILD] Zéro avertissement toléré : glyphe manquant, référence non résolue, ligne qui déborde, veuve, orpheline, titre isolé en bas de page. — MAISON
- **R-009** [BUILD] Polices incorporées. Chaque symbole utilisé (grec, mathématique, unités) est présent dans la police, vérifié au build. — MAISON
- **R-010** [BUILD] PDF final conforme PDF/A, validé par un validateur dédié, avec métadonnées renseignées (titre, auteur, langue fr). — ISO 19005, ISO 639

## C. Structure du livre

- **R-011** [AUTO] Ordre des parties : pages liminaires (faux-titre, titre, mentions légales, table des matières, avant-propos), corps du livre, parties finales (annexes, notes, glossaire, bibliographie, index). — CMOS
- **R-012** [AUTO] Hiérarchie des titres sans saut de niveau, numérotation continue, un seul titre de niveau 1 par chapitre. — CMOS
- **R-013** [AUTO] Système de citation unique pour toute la collection : auteur-date, sous la forme (Nom, année) ou (Nom, année, p. n). Les notes de bas de page ne servent qu'aux commentaires, jamais aux références. — CMOS, ISO 690
- **R-014** [AUTO] Chaque figure, tableau, encadré et équation numéroté est appelé dans le texte, porte une légende et suit une numérotation continue. Légende au-dessus des tableaux, au-dessous des figures. Figures en vectoriel quand c'est possible, sinon 300 ppp minimum. — CMOS
- **R-015** [AUTO] Les renvois internes (figure, tableau, chapitre, équation) sont des références croisées générées, jamais du texte tapé à la main. — MAISON

## D. Typographie française

- **R-016** [AUTO] Espace insécable avant `;` `:` `!` `?` et à l'intérieur des guillemets « ». — FR
- **R-017** [AUTO] Guillemets « » en texte courant, guillemets internes “ ”. Apostrophe typographique ’. Guillemets droits et apostrophe droite interdits hors code. — FR
- **R-018** [AUTO] Points de suspension : caractère unique « … », jamais accolé à « etc. ». — FR
- **R-019** [AUTO] Majuscules accentuées obligatoires (À, É, Ç…), y compris en titres et en capitales. — FR
- **R-020** [AUTO] Abréviations limitées à la liste fermée `doctrine/abreviations.txt` (n°, p., fig., tab., chap.…). Toute autre abréviation est refusée. — FR, MAISON
- **R-021** [AUTO] Trait d'union pour les mots composés, demi-cadratin pour les incises et les plages (pages, valeurs). — FR
- **R-022** [AUTO] Pas de double espace, pas d'espace en fin de ligne, pas d'espace avant une virgule ou un point. — FR
- **R-023** [BUILD] Texte courant justifié avec césure en langue française. Code et tableaux alignés à gauche. Nombres décimaux alignés sur la virgule. Au plus 2 lignes consécutives coupées, aucune coupure dans les nombres, les noms propres, le code ni sur la dernière ligne d'un paragraphe. Paramètres fixés : au moins 2 lettres avant et 3 après la coupure, aucun mot de moins de 5 lettres coupé, aucune coupure sur la dernière ligne d'une page. — FR, MAISON

## E. Nombres, unités, dates

- **R-024** [AUTO] Virgule décimale dans le texte et les tableaux du livre. Le point décimal est réservé au code et à ses sorties. — FR, ISO 80000-1
- **R-025** [AUTO] Milliers séparés par une espace insécable fine, jamais par un point ni une virgule. — ISO 80000-1
- **R-026** [AUTO] Espace insécable entre le nombre et le symbole d'unité. Symboles d'unités en romain, sans point ni pluriel. — ISO 80000-1
- **R-027** [AUTO] Unités limitées à `doctrine/unites.yml` (unités SI et unités acceptées avec le SI). Toute autre unité est refusée. — ISO 80000-1
- **R-028** [AUTO] Variables et symboles de grandeurs en italique. Unités, constantes (e, i, π), noms de fonctions (sin, ln) et opérateurs (d, Δ) en romain. — ISO 80000-2
- **R-029** [AUTO] Dates dans les tableaux, les données et les noms de fichiers au format AAAA-MM-JJ, heures en 24 h. Dans le texte, forme développée en français. — ISO 8601
- **R-030** [AUTO] Dans une même colonne de tableau, même nombre de décimales. Toute précision affichée est justifiée par les chiffres significatifs. — ISO 80000-1

## F. Références et identifiants

- **R-031** [AUTO] Une seule base bibliographique pour la collection. Chaque citation du texte existe dans la base et chaque entrée de la base est citée. — ISO 690
- **R-032** [AUTO] Chaque référence contient ses champs obligatoires (auteur, titre, année, éditeur ou revue, DOI ou ISBN s'il existe). — ISO 690
- **R-033** [HUMAIN] Les noms d'auteurs et les métadonnées sont vérifiés contre une source externe (DOI, catalogue) et jamais saisis de mémoire ni générés par l'agent. — ISO 690, MAISON
- **R-034** [AUTO] Chaque ISBN passe le contrôle de la clé. Un ISBN distinct par format (papier, PDF, ePub). — ISO 2108

## G. Code et sorties

- **R-035** [BUILD] Tout bloc de code est exécuté au build, et sa sortie réelle est insérée juste dessous. Le build échoue si une cellule échoue. Un bloc non exécutable porte l'étiquette explicite « pseudo-code ». — MAISON

## H. Éditorial, registre, mise en page

- **R-036** [AUTO] Aucun emoji ni pictogramme décoratif. Aucun motif listé dans `doctrine/interdits.txt` (superlatifs promotionnels, formules commerciales, texte éditorial entre crochets, noms retirés par décision). Contenu initial fourni dans `doctrine/interdits.txt`. — MAISON
- **R-037** [AGY] Registre universitaire : ton neutre, aucune formule promotionnelle, toute affirmation chiffrée ou factuelle appuyée par une source ou une démonstration. Preuve exigée pour chaque anomalie signalée (fichier:ligne). — MAISON
- **R-038** [BUILD] Une couleur distincte par tome, définie dans `config/palette.yml`. Test automatique, avec les seuils de `config/palette.yml`, sur l'écart de couleur (ΔE) et l'écart de teinte entre les couleurs de tous les tomes. La couleur est utilisée dans le texte (titres d'encarts, filets), pas seulement en couverture. Contraste texte-fond d'au moins 4,5:1. — MAISON, WCAG
- **R-039** [AUTO] Encarts à types fermés (définition, exemple, attention, exercice). Une seule mise en forme par type, identique dans tous les tomes. — MAISON
- **R-040** [BUILD] Format de page unique pour la collection : B5 portrait, 176 × 250 mm. Marges et grille définies dans le gabarit unique. Lignes de code limitées à 72 caractères, vérifiées par script. — ISO 216, MAISON

---

## Journal des décisions (v1)

- R-013 : auteur-date retenu, car il convient à des tomes de statistiques riches en références.
- R-023 : coupures 2/3, mots de moins de 5 lettres jamais coupés.
- R-036 : liste initiale d'interdits fournie, le nom « Feynman » y figure (décision prise pour le Tome II, étendue à la collection).
- R-040 : B5 retenu au lieu de A5. Un A5 laisse environ 60 caractères par ligne de code, trop peu pour des tomes de statistiques et de Python.

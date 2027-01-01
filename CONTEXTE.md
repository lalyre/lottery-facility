# Mémoire de travail de lottery-facility

## 20 décembre 2026 — Reprise

Création du suivi local avec AGENTS.md pour conserver le contexte entre conversations. Historique précédent partiel, reconstitué à partir des fichiers et commandes visibles.

Le dernier sujet identifié concerne les seuils de récupération au Keno. Le mode --filter de bin/target-recovery.mjs évalue un jeu existant sur des tirages fournis. Les jeux A, B et C sont disponibles à la racine.

### Commandes retrouvées pour le jeu A

    node bin/target-recovery.mjs --filter --profile profiles/keno.json --tickets-game game_10pc_30euros_A.txt --combinations DRAWS.txt --target 10
    node bin/target-recovery.mjs --filter --profile profiles/keno.json --tickets-game game_10pc_30euros_A.txt --combinations RANDOM56_16_A.txt --target 30

### Vérifications et prochaine étape possible

Le mode de filtrage a été vérifié dans le code. Deux paires de sorties .recovered.txt et .unrecovered.txt existent dans results/ sous les préfixes target-recovery-filter-2026-12-20T13-13-00-060Z et target-recovery-filter-2026-12-20T13-14-11-477Z. Aucun calcul relancé pendant cette session.

Si l’analyse reprend, confirmer les entrées et seuils associés aux sorties. Pour isoler l’effet du seuil, utiliser les mêmes tirages pour les deux valeurs.

## 2026-12-26 — Filtrage de AA1.txt

L’utilisateur observe que score(=0) et score(>0) conservent tout avec --senlect. Vérification par lecture de bin/filter-cli_1.mjs (ligne 26) avec Select-String. L’option documentée est --select ou -s. La faute de frappe explique vraisemblablement le filtre ignoré. Aucun changement du script. À vérifier en comparant les deux scores avec --select et --globalFailure "=0". Aucun calcul relancé.

## 2026-12-26 — Correction de filename dans bin/filter-cli_1.mjs
Avec --select, 7663 lignes passaient car la regex excluait le chemin Windows et les tirets. Capture étendue jusqu’à la parenthèse fermante. --globalFailure est commenté, =0 sans effet. Commande utilisateur sur AA1.txt avec chemin absolu record-000051 et Measure-Object à la place de la redirection, 6 401 lignes pour score(=0), 1262 pour score(>0), conformes au comptage Node indépendant. TOTO1.txt à régénérer.

## 2026-12-26 — Publication
Diff vérifié, git add et git commit limités à bin/filter-cli_1.mjs (af987ee), git push origin main réussi. Données et suivi conservés localement. Tests précédents non relancés.

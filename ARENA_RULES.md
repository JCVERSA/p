# Règles de session Arena — repo JCVERSA/p

Instructions permanentes de l'owner (enregistrées le 05/12/2026, valables pour
toutes les sessions Arena sur ce repo) :

## Pull requests et branches

1. **Ne jamais ouvrir de pull request.**
2. **Ne jamais fermer une pull request existante.** (La PR #1 « Nebula 2.9.x »
   reste ouverte telle quelle — on n'y touche pas, on ne la ferme pas.)
3. **Ne jamais merger la branche de travail.** `arena/01a05555-p` EST la
   branche principale de fait : tout le travail se committe et se pousse
   dessus, directement. Pas de merge, pas de rebase vers une autre branche,
   pas de squash.

La branche `arena/01a05555-p` porte à la fois le bot Nebula (racine du repo)
et l'app Android NoVaY (`novay/`) — c'est la seule branche vivante.

## Sync vers le repo de production (nebula-p)

4. **Après chaque mise à jour livrée sur `arena/01a05555-p`** (branche de
   travail), il faut **synchroniser `JCVERSA/nebula-p` (branche `main`)** —
   c'est LE repo de déploiement : `manage.sh` (installé en `nebula`) y fait
   son `git pull` (`REPO_URL = JCVERSA/nebula-p`, branche `main`).

   Méthode (historique, historique indépendant — aucun ancêtre commun avec
   le repo de travail) :
   - un **commit unique** au sommet de `main` de nebula-p, message
     `sync <version> (<résumé court>)` — ex. `sync 9.20 (episodes
     anime-sama page saison + client voiranime.homes DLE + defaut as)` ;
   - contenu **filtré : partie bot uniquement** (racine du repo) —
     JAMAIS `novay/`, `ARENA_RULES.md`, ni les workflows dev
     (`novay*.yml`, `pages.yml`, `nebula-probe.yml`,
     `.github/scripts/inject_release_meta.py`) — nebula-p ne porte que
     `android.yml` et `ci.yml` ;
   - les scripts de diagnostic bot (`scripts/sama-check.ts`,
     `scripts/lplaygo-check.ts`, `anime-doctor.ts`…) font partie du sync.

   Puis, sur le VPS : `./manage.sh update` (ou `nebula update`) — pull +
   build + redémarrage, avec verrou anti-batch-en-cours.

   Dernier état connu : sync `9.19n` (2026-11-09) ; **9.20 anime (client
   voiranime.homes DLE + epsJeton sama + défaut as) pas encore syncé** —
   le token Arena n'a pas les droits d'écriture sur nebula-p, l'owner le
   pousse ou reconnecte GitHub avec ce repo accessible.

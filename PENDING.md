# PENDING — changements à commiter (ledger du janitor git)

Repo public BODACC-api — les agents **ne commitent jamais** : ils ajoutent UNE ligne
par modification terminée, et le janitor (cron toutes les 5 min) commit + push.

Format d'une ligne :
  [ ] AAAA-MM-JJ HH:MM | <fichiers ou dossiers> | <message de commit>

Optionnel (pas de JOURNAL.md dans ce repo — le segment § est donc ignoré) :
  [ ] ... | ... | message | §Titre§Audience§Système§Utilisateur§Pages

Règles :
- Une ligne par modification terminée (message = ce que fait le commit).
- Ne pas commiter/pusher à la main — le janitor s'en charge.
- Le janitor coche [x] les entrées traitées et pousse tout sur GitHub.
[x] 2026-09-01 06:58 | README.md | docs : corrections
[x] 2026-09-06 11:20 | README.md docs/ar/recaps/README.md docs/de/recaps/README.md docs/en/recaps/README.md docs/es/recaps/README.md docs/fa/recaps/README.md docs/fr/recaps/README.md docs/he/recaps/README.md docs/hi/recaps/README.md docs/id/recaps/README.md docs/it/recaps/README.md docs/ja/recaps/README.md docs/ko/recaps/README.md docs/nl/recaps/README.md docs/pl/recaps/README.md docs/pt/recaps/README.md docs/ru/recaps/README.md docs/tr/recaps/README.md docs/uk/recaps/README.md docs/vi/recaps/README.md docs/zh/recaps/README.md docs/ar/coulisses/lexplorateur/README.md docs/de/coulisses/lexplorateur/README.md docs/en/coulisses/lexplorateur/README.md docs/es/coulisses/lexplorateur/README.md docs/fa/coulisses/lexplorateur/README.md docs/fr/coulisses/lexplorateur/README.md docs/he/coulisses/lexplorateur/README.md docs/hi/coulisses/lexplorateur/README.md docs/id/coulisses/lexplorateur/README.md docs/it/coulisses/lexplorateur/README.md docs/ja/coulisses/lexplorateur/README.md docs/ko/coulisses/lexplorateur/README.md docs/nl/coulisses/lexplorateur/README.md docs/pl/coulisses/lexplorateur/README.md docs/pt/coulisses/lexplorateur/README.md docs/ru/coulisses/lexplorateur/README.md docs/tr/coulisses/lexplorateur/README.md docs/uk/coulisses/lexplorateur/README.md docs/vi/coulisses/lexplorateur/README.md docs/zh/coulisses/lexplorateur/README.md | docs : données et récapitulatifs à jour
[x] 2026-09-19 18:45 | README.md docs/*/recaps/README.md | docs : données et récapitulatifs à jour
[x] 2026-10-15 15:00 | README.md .gitignore | docs : page d'accueil
[x] 2026-10-15 16:00 | README.md docs/fr/README.md | docs : page d accueil et version francaise
[x] 2026-10-15 01:39 | docs/es/README.md docs/de/README.md docs/it/README.md docs/pt/README.md | docs : accueil es de it pt
[x] 2026-10-15 01:41 | docs/ar/README.md docs/he/README.md docs/hi/README.md docs/fa/README.md | docs : accueil ar he hi fa
[x] 2026-10-15 01:42 | docs/id/README.md docs/vi/README.md docs/ja/README.md docs/ko/README.md docs/zh/README.md | docs : accueil id vi ja ko zh
[x] 2026-10-15 01:44 | docs/nl/README.md docs/pl/README.md docs/ru/README.md docs/tr/README.md docs/uk/README.md | docs : accueil nl pl ru tr uk
[x] 2026-10-15 19:00 | docs/en/README.md | docs : accueil en
[x] 2026-11-30 16:05 | README.md URLLIST.md docs/**/README.md docs/**/URLLIST.md | liens alignes sur les URL reellement en 200 : 309 redirections (301/308) remplacees par leur cible finale, 21 appels d API ramenes a l ID seul (/api/bodacc/annonces/{id} — le slug complet repondait 404), 21 liens /api/bodacc -> /api/docs ; exemple d annonce invente (C202601972306, 404) remplace par une annonce reelle (C2026021815184). Controle : 1587/1589 liens en 200 (restent un point de fin de phrase et le gabarit {locale}).
[ ] 2026-12-06 00:55 | backend/main.py (VPS /opt/bodacc, hors depot) | SLUG TRONQUE — CORRIGE ET VERIFIE : la colonne annonces.slug est stockee tronquee a la premiere virgule (« ...-280624-alogea » pour « ALOGEA, Habitat PV 6 ») alors que annonces.commercant est complet ; les deux blocs qui construisent annonces_recentes d'une fiche entreprise servaient ce slug stocke tel quel, d ou des 308 emis par nos propres fiches vers le slug canonique. Recalcul avec generate_slug() dans les deux blocs + suppression du garde-fou « 000000000 not in _canon » qui rejetait le slug canonique des SIREN placeholder. Verification : 257 liens internes sur 4 pages types, 257 en 200, zero 308 ; 6 entreprises a virgule, 20 liens sur 20 en 200 ; API reconstruite, caches Redis et nginx purges. |

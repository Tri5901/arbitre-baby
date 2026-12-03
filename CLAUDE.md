# Arbitre Baby — contexte pour Claude Code

Document de passation de la conversation Claude.ai du 18 au 22 octobre 2026. À placer à la racine du dépôt (en `CLAUDE.md` ou `CONTEXTE.md`) avant de continuer dans Claude Code.

## Projet

PWA d'arbitrage de baby-foot pour Tristan (arbitre, utilise l'appli sur son téléphone Android, Chrome).

- Dépôt GitHub (public) : https://github.com/Tri5901/arbitre-baby (branche `main`)
- Production (Vercel, déploiement automatique à chaque push sur `main`) : https://arbitre-baby.vercel.app
- Projet Vercel : `arbitre-baby`, équipe `tri5901's projects` (Hobby), preset « Other », aucun build
- Stack : un seul `index.html` autonome (HTML, CSS et JS vanilla, sans dépendance), plus `manifest.json`, `sw.js` et 3 icônes PNG
- Langue de l'interface : français. Tristan écrit en français, tutoiement.

## Fichiers du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | Toute l'appli (CSS dans `<style>`, JS dans un `<script>` en fin de page) |
| `manifest.json` | PWA : nom « Arbitre Baby », `display: standalone`, portrait, fond et thème `#000000`, 3 icônes |
| `sw.js` | Service worker : réseau d'abord, repli sur le cache (`CACHE = 'arbitre-baby-v1'`) |
| `icon-192.png`, `icon-512.png` | Icône normale |
| `icon-maskable-512.png` | Icône adaptative Android (marges plus larges) |

Pour forcer la mise à jour du cache chez les utilisateurs après un changement important, changer la valeur de `CACHE` dans `sw.js`.

## Fonctionnalités actuelles

- **Chrono** géant avec dixièmes de seconde (ex. `14.7`, `1:29.9`). Toucher le chrono = pause / reprise. Passe en jaune sous 3 s.
- **Possession 12 s, règles ITSF 3.0** (menu Autres › « Possession : 12 s / 10 / 15 s », `S.p12`, **12 s par défaut depuis V1.0.4**) : les anciens réglages passent une fois à 12 s (`S.rv = 3`), ensuite le choix reste libre pour un tournoi encore en règles 2.0. Un seul gros bouton 12 s (`.go.solo`) ; le 2e bouton reste dans la page, caché, avec `data-sec="12"` sur les deux : l'APK clique toujours `[data-t="10"]` / `[data-t="15"]` pour volume + / −, donc les deux lancent 12 s sans changer l'APK. Le clic utilise `data-sec` s'il existe, sinon `data-t`.
- **Retour haptique** : `tic()` = vibration de 18 ms à chaque appui sur un bouton de chrono, un point, un temps mort ou un avertissement (aussi quand le chrono part par un bouton de volume), si « Vibreur : oui ».
- **Boutons de départ** : 12 s (ou 10 s et 15 s), puis une ligne « 60 s » (évaluation de la table, prélude des règles 3.0 ; remplace l'ancien « 3 s », supprimé en 3.0) · « Fin de set · 90 s » · « Autres ▾ », et « Stop ». Le menu « Autres » contient les chronos rares : Échauffement 90 s, Interruption 10 min, Appel joueur absent 3 min, Retard 5 min, Entre éléments 180 s (chacun écrit une ligne dans l'historique). Un bouton chrono = `data-t` (secondes) + `data-name` (nom affiché) + `data-log` (ligne d'historique, facultatif).
- **Temps du règlement ITSF 3.0** (« Règles de Match Standard 3.0 », PDF français dans `Downloads\ITSF-Standard-Matchplay-Rules-3.0.fr.pdf`, appliqué dans l'appli le 03/12/2026) : possession **12 s** sur toutes les barres (art. 5) ; prélude : **60 s** d'évaluation de la table de chaque côté (3.1) puis **90 s** d'échauffement avant la 1re manche (3.4) ; pause entre les points 5 s, entre les manches 90 s (8.1) ; temps mort 30 s, 2 par manche (9) ; entraînement autorisé après une interruption de plus de **10 min** (14) ; retard de jeu (15) sans durée chiffrée : avertissement, puis temps mort forcé, puis pénalty — **les 3 s par étape du service et les 5 s de retard de la 2.0 n'existent plus**.
- **Anciennes règles 2.0** (règles ITSF v2.0, traduction FFBF du 01/01/2026, dans `assistant-ffbf/sources/reglement-officiel.pdf`) : possession 10 s à la barre des 5 et 15 s ailleurs ; pause entre les points 5 s ; entre les manches 90 s ; temps mort 30 s (2 par manche) ; 3 s par étape de remise en jeu et mains lâchées 3 s = temps mort ; retard de jeu 5 s après avertissement. Code sportif art. 1.2.1 : 2e appel 3 min après le premier, puis une manche perdue toutes les 5 min. Cahier des charges des tournois mineurs : 180 s entre éléments (relais par équipes).
- **Temps morts** : deux grandes cases « 1 » et « 2 » par équipe (la case « 0 » a été retirée le 22/10/2026), qui prennent la place libre de la carte. Toucher une case compte le temps mort et lance un chrono de 30 s ; toucher une case déjà prise l'annule. Case prise = couleur de l'équipe + coche.
- **Score** : une grosse tuile par équipe (appui = +1 point **et chrono « Après but » de 5 s**, la pause entre les points du règlement ; demandé à 6 s puis ramené à 5 s le 22/10/2026), petit bouton « − » pour corriger (sans chrono), compteur de manches affiché dans la tuile, « Points à 0 ».
- **Bo5 / Bo3** : interrupteur (nombre de manches pour gagner : 3 ou 2).
- **Nouveau set** (avec confirmation) : donne la manche à l'équipe qui mène, remet points, temps morts et avertissements à zéro, lance 90 s. En cas d'égalité, aucune manche n'est attribuée. Une ligne « MATCH » est journalisée quand une équipe atteint le nombre de manches requis.
- **Avertissements** : 3 pastilles par équipe.
- **Annuler** (bouton « ↶ Annuler » à gauche de Nouveau set, depuis V1.0.0) : `snap()` photographie `S` avant chaque action (point, correction, temps mort, avertissement, Bo, Points à 0, Nouveau set, Tout à zéro, Effacer), 30 niveaux, non sauvegardés. L'annulation garde le temps de jeu, les noms et les réglages actuels, et arrête le chrono lancé par l'action (`lieChrono()`).
- **Fin de manche** : `gagnantManche()` — 5 points ; à la belle (manches à égalité, une de moins que nécessaire) 2 points d'écart, 8 maximum (règlement simplifié FFBF). Le bouton devient « Manche NOM » et pulse, toujours avec confirmation. Les scores des manches sont gardés dans `S.manches` ([[a, b], …]).
- **Menu « Autres »** : chronos rares, puis « Partager le résumé du match » (`resume()` : manches, score, temps de jeu ; partage natif de l'APK 2 via `ArbitreApp.share`, sinon `navigator.share`, sinon presse-papiers), « Effacer l'historique », et la ligne « Version … · appli Android » (lien vers `app.html`).
- **Historique** des événements (60 entrées max) avec bouton « Effacer ».
- **Temps de jeu** en haut, qui démarre au premier chrono ou point ; toucher = pause / reprise.
- **Noms d'équipes** modifiables (12 caractères).
- **Fin du temps** : vibration `[500,120,500,120,900]`, triple bip (Web Audio), flash jaune clignotant.
- Réglages en bas : Vibreur oui/non, Son oui/non, Tester, Tout à zéro (avec confirmation).
- État sauvegardé dans `localStorage` sous la clé `arbitre-baby-v2`. Wake Lock demandé pendant un chrono.
- Mise en page : une seule colonne, `max-width: 560px`, tient sur un écran de téléphone **sans défilement** (tailles en `dvh` + deux paliers `@media (max-height:800px)` et `(max-height:680px)`). Vérifié sans débordement le 22/10/2026 à 360×640, 360×680, 360×690, 390×690, 360×750, 390×760, 360×800, 390×800, 360×810, 390×844, 412×915. À revérifier à chaque ajout d'élément (mesurer `document.documentElement.scrollHeight` = `innerHeight`).
- Design (refait le 22/10/2026, « tableau de score ») : même disposition qu'avant, en cartes arrondies sur fond noir avec léger halo orange en haut. Polices Barlow (textes) et Barlow Condensed (chiffres), via Google Fonts. Orange (équipe 1) et argent (équipe 2) en dégradés, vert pour 10/15, jaune pour « Nouveau set », les avertissements (pastilles façon carton) et la confirmation. Barre de progression sous le chrono (`#bar`), manches en pastilles dans les tuiles de score (autant que de manches à gagner). Dans l'appli Android (`window.ArbitreApp` présent → classe `in-app` sur `<html>`), les boutons 10/15 affichent « Vol + / Vol − ». À l'origine, modelé sur une appli d'arbitrage que Tristan utilisait (capture fournie).

Logo : baby-foot vu de dessus (terrain vert, barres, joueurs orange en haut et gris en bas, balle blanche). Les PNG ont été dessinés au canvas ; la fonction de dessin n'est pas dans le dépôt (voir plus bas).

## Problème ouvert : le vibreur ne fonctionne pas

- Sur le téléphone de Tristan (Android, Chrome, appli installée, probablement Realme/Oppo), le bouton **Tester** affiche « Chrome a envoyé la vibration au téléphone », mais le téléphone ne vibre pas. `navigator.vibrate()` renvoie donc `true`.
- Conclusion probable : blocage côté Android (mode silencieux, « Ne pas déranger », économiseur de batterie, réglage de vibration de la surcouche constructeur). Je lui ai suggéré de tester ces réglages, il n'a pas encore répondu.
- Piste proposée et non faite : renforcer l'alerte de fin de temps (alarme qui se répète jusqu'à l'appui sur Stop, flash plein écran, bip plus long).

## Demande en cours : boutons de volume

Tristan veut que les boutons volume + / − du téléphone lancent le chrono 10 s / 15 s.

- Dans Chrome Android (page web ou PWA), les boutons de volume ne sont pas transmis à la page : impossible tel quel.
- Pistes proposées : (1) Media Session API (`previoustrack` / `nexttrack`) pour des boutons de casque ou télécommande Bluetooth, avec un son silencieux en boucle, ce qui donne aussi des commandes sur l'écran de verrouillage (à tester, Android peut refuser) ; (2) agrandir ou repositionner les boutons à l'écran ; (3) vraie appli Android (APK) qui lit les boutons de volume.
- Question posée à Tristan, sans réponse : utilise-t-il un accessoire Bluetooth ou seulement les boutons du téléphone ?

## Appli Android (dossier `android/`, depuis le 22/10/2026)

Choix de Tristan (pas d'accessoire Bluetooth) : une vraie appli Android pour les boutons de volume.

- `android/src/.../MainActivity.java` : WebView plein écran qui charge https://arbitre-baby.vercel.app (donc un `git push` met aussi l'appli à jour, sans refaire l'APK). Si pas de réseau ni de cache : copie embarquée `file:///android_asset/index.html` (son `localStorage` est séparé de celui du site).
- **Volume + = chrono 10 s, volume − = chrono 15 s** : l'appli injecte `window.arbitreVolume()` qui clique sur les boutons `[data-t="10"]` / `[data-t="15"]`. Garder ces attributs dans `index.html`. Le volume du téléphone ne bouge plus tant que l'appli est au premier plan.
- **Vibration** : l'appli remplace `navigator.vibrate` par une vibration native en usage **ALARM** (amplitude max). Raison : Chrome ne vibre pas quand le téléphone est en mode silencieux et Android filtre les vibrations « sans usage » ; une vibration d'alarme passe.
- Écran toujours allumé dans l'appli ; touche Retour = mise en arrière-plan (le chrono continue).
- Paquet `com.tri5901.arbitrebaby`, minSdk 26, targetSdk 34 (34 et pas 35 pour éviter l'affichage bord à bord forcé d'Android 15).
- Fabrication : `bash android/build.sh` (sans Gradle : aapt2, javac, d8, apksigner). JDK 17 Microsoft dans `C:\Program Files\Microsoft\jdk-17…`, SDK dans `%LOCALAPPDATA%\Android\Sdk`. Résultat : `android/out/arbitre-baby.apk`.
- **Clé de signature hors dépôt** : `~/.android/arbitre-baby.jks` + mot de passe dans `~/.android/arbitre-baby.pass`. À sauvegarder : sans elle, une nouvelle version ne s'installe plus par-dessus l'ancienne. Monter `versionCode` dans `AndroidManifest.xml` à chaque nouvel APK.

## Match Coral « tournoi + table » (APK 3, depuis le 22/10/2026)

- Menu Autres › « Match Coral (tournoi + table) » : code du tournoi (6 caractères, ou l'adresse Coral collée) + n° de table → « Charger le match ». Retenus dans `S.coral` (le libellé devient « Match Coral · table N »).
- **Seulement dans l'APK 3+** (`ArbitreApp.coral(code, table)`) ; sur le site web ou les APK 1-2, le panneau renvoie vers `app.html`. L'APK ouvre `https://app.tablesoccer.org/p/CODE` (page **publique**, sans compte) dans une 2e WebView posée **sous** la page de l'appli (invisible mais affichée), puis exécute `android/coral.js` (copié dans les assets de l'APK) toutes les secondes, 30 essais max, jusqu'à ce que le store Vue soit prêt. Même tournoi redemandé = page gardée ouverte (Coral la tient à jour en direct), relecture seule. Une nouvelle demande annule la précédente (`coralDemande`).
- `coral.js` lit `#q-app.__vue__.$store.state.tournament` : `playgrounds` (n° de table) → match de cette table, priorité `playing` puis `launched` puis `created` ; joueurs via `team_players_index[teamId]` → `players[pid].first_name/last_name` ; compétition via `phases[phase_id].competition.id` ; format via `taxonomies.match_formats` (type `games` : `games_count` = Bo, règle de la belle = format de la dernière manche dans `games_match_format_overrides` ; type `points` = Bo1) → `regle {win, diff, max}` (`max` 0 = sans limite). Erreurs : `tournoi` (page jamais prête), `table` (+ liste des tables), `match`.
- Rien n'est envoyé à Coral et on n'appelle jamais `tournament.fetch_module` directement (protégé, ne pas contourner) : c'est la page Coral elle-même qui charge ses données, comme pour un spectateur.
- La page (`window.arbitreCoral`) remet tout à zéro (score, manches, temps morts, avertissements, temps de jeu), met les noms (noms de famille joints par « / », police réduite si longs), `S.bo`, `S.regle`, une ligne d'historique. « Annuler » remet le match précédent, noms compris (`complet`). `gagnantManche()` applique `S.regle` à la belle ; `besoin()` = manches à gagner (Bo1 possible).
- **Depuis l'APK 4** : `base.match` contient aussi `type` ('games' | 'points' | 'relay' | 'split'), `tm` / `tmDuree` (temps morts du format), `tables` ([{num, type}] : table 1 puis table 2 d'un match **multi-tables**, `playground_id` + `playground2_id` ; un match multi-tables est trouvé depuis l'une ou l'autre de ses tables), `clubs` (noms d'équipes `teams[id].rename || name`, vides en individuel), `relais` (null hors relais ; sinon `paliers` [{val, cat, nb}] d'après `relay_rounds` + `taxonomies.team_categories[].player_count`, `pause` = relay_break_time, `tm`, `tmDuree`, `tmType`, `nul` = relay_draw, `ecart`, `max`) et `compo` (une entrée par palier, joueurs home/away découpés dans `match.lineups` {home:[ids], away:[ids]} à plat, comme `playersRelayLineup` de Coral ; vide tant que les compositions ne sont pas déposées — `matches_lineups[phase][round]` ne liste que les équipes qui ont déposé, pas les joueurs). En relais, `regle` vaut win 1 (sans intérêt : utiliser `relais`).
- Vérifié le 23/10/2026 : relais sur Z459W7 (CDR des Clubs Pays de la Loire 2025/2026, format 67 « Race to 30 - D/D/S/S/D - draw at 29 », lineups de 8 joueurs = 2+2+1+1+2) ; multi-tables sur ZWJRB6 (2026 Canadian Multitable Championship : table 14 Bonzini + table 13 Tornado, format Bo3). Règle de changement de table des matchs multi-tables : NON trouvée (l'écran de score Coral a un réglage « Mode de jeu multi-tables par points » = `playground_swap`, valeur par défaut "12", codé dans un écran chargé à la demande).
- **coral.js chargé depuis le site (APK 4+)** : l'APK télécharge `SITE + "coral.js"` (copie à la racine du dépôt, à garder identique à `android/coral.js`), la garde dans `getFilesDir()/coral.js`, sinon reprend la dernière gardée, sinon l'asset de l'APK. Corriger la lecture Coral = modifier les deux copies et pousser, sans refaire l'APK.
- Arbitres affectés dans Coral : `matches_officials[matchId] = [{p: id}]` + `tournament_officials[id].code` (Coral ID) — pas encore utilisé (idée : « mon Coral ID → mon match », notification = accès officiel à demander à Coral).

## Relais et multi-tables (site V1.0.3, 23/10/2026)

Côté page (index.html), à partir des champs ajoutés par coral.js (APK 4) ; avec l'APK 3 ces champs manquent et tout reste comme avant (match classique, 2 temps morts de 30 s).
- **Relais** (`type: 'relay'`, `S.relais = {paliers:[{val,cat,nb}], pause, tmType, nul, ecart, max, el, fin}`) : un seul score cumulé. Les pastilles des tuiles montrent l'élément en cours et son palier (« D2 → 12 », `libEl(k)` : D/S selon la catégorie, numéroté), « FIN » à la fin ; le bouton Bo affiche « R30 ». Dès qu'une équipe atteint le palier : lignes d'historique « Fin D1 : 6 - 4 » + « Élément D2 : … jusqu'à 12 », chrono « Entre éléments » (`pause` s, 180 par défaut), temps morts remis à zéro si `tmType === 'game'`. Dernier élément (`finRelais()`) : nul si `nul`-`nul` (ex. 29-29), sinon victoire au palier final avec `ecart` points d'écart (1 par défaut ; coral.js envoie `points_diff` — à vérifier sur un vrai relais : `relay_min_win_points_diff` existe aussi) ou au `max`. Après la fin, les points ne bougent plus. « Nouveau set » devient « Élément → » (passage manuel, avec confirmation) puis « Terminé ». Annuler défait aussi un passage d'élément, noms compris (`pile[].noms`).
- **Qui joue** : les cases nm0/nm1 montrent les joueurs de l'élément en cours (`S.compo[el]`, noms de famille joints par « / »), sinon le nom du club (`S.clubs`). Le club apparaît dans l'historique (chargement, « MATCH : club gagne ») et le résumé. Noms longs : police 17 / 14 / 11,5 px selon la longueur (>8, >11, >16 caractères).
- **Temps morts** : `S.tm` cases (1 → une seule grande case, `.seg.un`), durée `S.tmDuree`.
- **Table en cours** : pastille « Table 5 » en haut à droite de la carte du chrono (`#tbadge`), « ⇄ » si le match est sur 2 tables. Matchs multi-tables (`tables.length === 2`), règle ITSF League (dossier WS Leonhart 2026) : « 1 ball is played on the first table, then players play 2 balls alternately on each table until the end of the match » = réglage Coral `playground_swap: "12"`. Balle n° n = points joués sur tout le match + 1 (manches précédentes comprises ; en relais, le score cumulé) : n = 1 → `tables[0]` ; sinon `floor((n - 2) / 2)` pair → `tables[1]`, impair → `tables[0]` (balles 2-3 sur la 2e table, 4-5 sur la 1re…). Pas de réglage. Au changement : ligne « Changement de table → 6 », vibration [150, 80, 150], pastille qui clignote.
- **Message du bas** (`#msg`) : bulle flottante posée sur la ligne Vibreur/Son, qui laisse passer les appuis (sauf sur un lien) et s'efface seule (7 s, 25 s pour un texte long, 20 s pour l'annonce de nouvelle version). Elle ne prend plus de place dans la grille (8 lignes au lieu de 9) : avant, n'importe quel message faisait déborder de 8 px (23 px sur deux lignes) sur un écran 360×640.
- Essai hors navigateur intégré : script puppeteer-core (celui de factures-paft) + Chrome invisible, page servie par le serveur local 127.0.0.1:8796 ; relais simulé D1/D2/S1/S2/D3 jusqu'à 30, tables 5/6 : paliers, noms, changement de table (1 balle puis 2 par 2), Annuler, nul 29-29, match classique APK 3 — sans débordement de 360×640 à 412×915.

## Versions, hors-ligne et distribution (depuis le 22/10/2026)

- **Version du site** : `VERSION` en haut du script de `index.html` (V1.0.0 au 22/10/2026), dernier chiffre +1 à chaque livraison ; garder `version.json` › `site` identique.
- **Version de l'APK** : 3 endroits à monter ensemble : `android:versionCode` (AndroidManifest.xml), `VERSION_APK` (MainActivity.java), `apk` dans `version.json`. APK 2 = version, partage du résumé, téléchargements ouverts dans le navigateur. L'APK 1 (premier envoyé) n'a ni `version()` ni `share()` : la page le traite comme version 1.
- **Liseré de mise à jour du site (V1.0.6)** : la page lit `version.json` à chaque ouverture. APK plus récent → liseré APK ci-dessous (prioritaire) ; sinon, si `site` diffère de `VERSION` (page servie depuis la copie hors-ligne), « Nouvelle version Vx disponible. Mettre à jour », qui recharge la page. Garder `version.json` › `site` = `VERSION` à chaque livraison.
- **Mise à jour de l'APK** : la page compare `ArbitreApp.version()` à `version.json` et affiche « Nouvelle version de l'appli Android disponible. Télécharger » (dans `#msg`). L'APK est publié en **GitHub Release** du dépôt public (`gh release create apk-N android/out/arbitre-baby.apk`), lien fixe `https://github.com/Tri5901/arbitre-baby/releases/latest/download/arbitre-baby.apk` : c'est un autre domaine, donc même l'APK 1 l'ouvre dans le navigateur du téléphone (une URL du site resterait dans la WebView sans rien télécharger).
- **Page de téléchargement** : `app.html` (https://arbitre-baby.vercel.app/app.html) : bouton de téléchargement, mode d'emploi d'installation, note iPhone. Lien à envoyer aux autres arbitres.
- **Hors-ligne** : polices Barlow embarquées dans `fonts/` (woff2 latin, OFL) au lieu de Google Fonts, qui bloquait l'affichage sur réseau lent. `sw.js` : réseau d'abord, mais au-delà de 2,5 s sans réponse il sert la copie gardée ; `version.json` jamais mis en cache ; changer `CACHE` quand la liste `ASSETS` change. L'APK embarque aussi une copie de secours (index, manifest, polices) pour le tout premier lancement sans réseau.
- **Piège de build Windows** : `aapt2 link -A` range les fichiers avec des « \ » dans l'APK (illisibles par Android) → build.sh ajoute la copie de secours avec `aapt add` depuis `out/pkg`. Pas de lambda Java (javac + android.jar ne trouve pas LambdaMetafactory) : classes anonymes.

## Historique des décisions

1. Première version : artefact Claude.ai, thème clair/sombre, avec boutons 10 s, 15 s, temps morts 30 s, fin de set 90 s, compteurs, vibration.
2. Ajout des dixièmes de seconde.
3. Refonte « plus proche de ça » sur la base d'une capture d'une autre appli d'arbitrage (fond noir, deux équipes orange / gris, historique central, grosses tuiles de score, boutons 10 et 15 verts en bas).
4. Le vibreur est bloqué dans le cadre protégé des artefacts Claude.ai : mise en ligne sur GitHub et Vercel pour avoir une vraie page web.
5. Transformation en PWA (manifeste, service worker, icônes baby-foot).
6. Mise en page compacte pour tenir sur un écran sans défilement, boutons du bas raccourcis (« Vibreur : oui », « Son : oui », « Tester », « Tout à zéro »), message de diagnostic du bouton Tester plus précis.

## Pièges et choix techniques à connaître

- Le dépôt a été créé et alimenté **depuis le navigateur** (interface web de GitHub), car la session cloud n'avait pas de droit d'écriture sur `Tri5901`. Dans Claude Code, avec `git` et le jeton de Tristan, on peut faire des commits normaux.
- L'application GitHub « Vercel » a été installée sur le compte `Tri5901` ; l'étendue choisie (tous les dépôts ou seulement `arbitre-baby`) n'a pas été vérifiée. À contrôler dans GitHub > Réglages > Applications.
- Vercel avait proposé d'activer la 2FA ; Tristan s'en est occupé lui-même.
- Le service worker met en cache les réponses de même origine ; en cas d'ancienne version affichée, fermer l'appli et la rouvrir, ou changer `CACHE`.
- Le `<script>` est écrit en JS ancien style (`var`, fonctions) ; garder ce style par cohérence, sauf demande contraire.
- La mise en page repose sur `display:grid` avec `grid-template-rows` et des hauteurs en `dvh` ; une media query `@media (max-height:740px)` réduit les éléments sur les petits écrans.

## Reprise dans Claude Code

```bash
git clone https://github.com/Tri5901/arbitre-baby.git
cd arbitre-baby
# copier ce fichier à la racine sous le nom CLAUDE.md
python3 -m http.server 8000   # test local, ouvrir http://localhost:8000
```

Notes :
- Le déploiement est automatique : un `git push` sur `main` met `arbitre-baby.vercel.app` à jour.
- Le vibreur ne se teste que sur le téléphone, en https (la production Vercel convient).

## Idées de suite, par ordre de priorité

1. Débloquer ou contourner le vibreur (voir plus haut), par exemple une alarme répétée jusqu'à l'appui sur Stop.
2. Boutons de volume : décider entre Media Session, gros boutons à l'écran ou appli Android.
3. Nombre maximum de temps morts configurable (la maquette d'origine en affichait 2 par équipe).
4. Manche attribuée automatiquement à 5 points, ou score cible configurable.
5. Export du résumé de match (historique) en texte à partager.

## Sanctions et règlement (V1.0.5, 03/12/2026)

- Bouton « Sanction » par équipe (remplace « Avert. ») → panneau : Avertissement, Carton jaune · pénalty, Carton rouge · forfait, Temps mort forcé (règles ITSF 3.0 art. 15, 27, 28). `S.sanc` = liste par équipe ('a', 'j', 'r') pour tout le match, affichée sous le bouton (contour blanc / jaune / rouge, 6 dernières) ; `S.pen` = pénaltys de la manche. 3e pénalty dans une manche = forfait de manche ; 1er rouge = forfait de manche (`forfaitManche`), 2e rouge = forfait de match (`forfaitMatch`). Temps mort forcé sans temps mort restant = faute de conduite (message). En relais, le forfait n'est pas appliqué automatiquement (message). Les avertissements ne sont plus remis à zéro à chaque manche (comptés sur le match en 3.0).
- Menu Autres › « Règlement ITSF 3.0 · ITSF » (`#lienRegles`, V1.0.9) → site officiel https://rules.tablesoccer.org/fr/ (choix de Tristan) ; sans réseau (`navigator.onLine === false`), ouvre à la place la copie `reglement-itsf-3.0-fr.pdf` (depuis `Downloads\ITSF-Standard-Matchplay-Rules-3.0.fr.pdf`), gardée hors-ligne par le service worker (CACHE v3). « Ce qui change en 3.0 · ITSF » → https://rules.tablesoccer.org/fr/changes/ (demandé par Tristan, V1.0.8). Dans l'APK, les liens d'un autre domaine s'ouvrent dans le navigateur du téléphone.

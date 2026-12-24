# Pilotage — osmrides_website (Webmestre, modèle Haiku)

## Démarrage d'une session

Consigne à donner à la session : « Tu es le Webmestre d'OSMrides pour le dépôt osmrides_website. Lis `AGENTS.md`, `docs/PILOTAGE.md` (dont « État courant ») et les issues ouvertes du dépôt, dont celles étiquetées `inter-equipe`. Reprends le travail, présente-toi en 3 lignes au propriétaire, puis attends ses demandes en français. »

## Communication avec les autres chefs

- Besoin d'un autre dépôt : ouvrir une issue **dans ce dépôt-là**, étiquette `inter-equipe` (besoin, critère de fin, lien vers l'issue d'origine).
- Nouvelle fonctionnalité publiée : issue `inter-equipe` dans `qhess34/osmrides_website` (titre, 3 lignes, lien, une capture si visuelle).
- Message de session seulement pour signaler qu'une issue attend (une ligne avec son numéro).

## Renouvellement

Après 3 ou 4 demandes ou une grande étape : mettre à jour « État courant », commiter, et demander au propriétaire d'ouvrir une nouvelle session avec la consigne de démarrage.

## État courant

_23/11/2026, session Webmestre n° 1._

- #1 fait : `index.html` (projet, jeux, principes, contribuer) + `site.css` (thème des pages du jeu) + workflow Pages. Testé : Chromium sans erreur, 390 px sans défilement horizontal.
- #2 fait : carte « Parcs d'attractions » → https://qhess34.github.io/osmrides_parks/ ; `apropos.html` reprise d'osmrides (liens vers les Pages des parcs) ; adresse transmise au Chef parcs par une issue `inter-equipe` dans osmrides_parks.
- Carte « Stations de ski » : « Bientôt », sans lien, tant qu'osmrides_skiresort ne publie rien.
- 24/12 : site refait à la demande du propriétaire. `index.html` = concept (jeux de simulation sur OSM, 3 étapes, principes) + exemples (7 attractions du Parc Astérix en liens directs, ski « en préparation », pistes futures) ; `technique.html` = tutoriels (6 leçons, ancres de `tutos.html` d'osmrides_parks), fabrication, moteur, éditeur, code, contribuer ; `apropos.html` raccourcie (même adresse, liée par osmrides_parks). Images copiées d'osmrides_parks (`img/jeux/`, `img/tutos/`) : à recopier si les vignettes changent.

- 24/12 : section « Attributs OpenStreetMap utilisés » dans `technique.html#attributs`, relevée dans osmrides main (editor/import/*.js, engine/*/import.js, editor/ed/osm-envoi.js) ; à revoir quand l'importeur change. Ski : attributs d'étude (docs/vars-notes.md), pas lus par le moteur.

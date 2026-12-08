---
name: velox-theme
description: Crée des thèmes CSS personnalisés pour la messagerie VELOX (couleurs, arrondis, polices, panneaux animés, mise en forme des messages). Utiliser quand on demande un thème, un skin, une apparence ou du CSS personnalisé pour VELOX.
---

# Créer un thème CSS pour VELOX

VELOX est une messagerie (serveurs, salons, messages privés, appels) disponible sur le web, sur PC (Windows) et sur Android.
Un thème est un bloc de CSS que l'utilisateur colle dans **Paramètres → Mode Développeur → CSS personnalisé** (le Mode Développeur doit être activé). Il ne change que son propre affichage, sur tous ses appareils.
Guide officiel : https://chat.velox-panel.org/docs/css.html (fonds d'écran : https://chat.velox-panel.org/docs/css.html#fond)

## Méthode

1. Comprendre l'ambiance voulue : couleurs, clair ou sombre, sobre ou ludique, PC seulement ou partout. Si la demande est vague, choisir une direction originale plutôt que de poser dix questions.
2. **Toujours commencer par les variables dans `:root`** : elles pilotent presque toute l'interface et restent stables d'une version à l'autre. Les variables du CSS personnalisé remplacent celles du thème choisi dans l'appli.
3. Ajouter ensuite des règles sur les classes seulement si l'idée l'exige (animations, panneaux, bulles, arrondis…).
4. Vérifier le contraste : `--text` sur `--bg`, `--bg2`, `--bg3` (ratio ≥ 4.5:1) et `--accent-fg` sur `--accent`.
5. Pour un effet réservé au PC (survol à la souris), l'entourer de `@media (min-width: 901px) and (hover: hover) { … }` : sur téléphone, seules les couleurs s'appliqueront.
6. Répondre avec **un seul bloc ```css** prêt à coller, commenté en français, suivi de deux phrases maximum : ce que fait le thème et comment l'installer.

## Variables (valeurs du thème sombre de base)

| Variable | Rôle | Base |
|---|---|---|
| `--bg` | fond principal (zone des messages) | `#000000` |
| `--bg2` | panneaux, fenêtres, menus | `#0a0a0a` |
| `--bg3` | champs, cartes, blocs de code | `#161616` |
| `--text` | texte principal | `#ededed` |
| `--muted` | texte secondaire (heures, descriptions) | `#8f8f8f` |
| `--accent` | boutons principaux, élément actif | `#fafafa` |
| `--accent-fg` | texte posé sur l'accent | `#000000` |
| `--danger` / `--ok` / `--warn` | rouge / vert (en ligne) / orange (absent) | `#ef4444` / `#22c55e` / `#f59e0b` |
| `--radius` | arrondi des boutons et champs | `6px` |
| `--font` / `--mono` | police du texte / du code | Inter / Cascadia Code |
| `--sidebar-w` | largeur de la colonne des salons | `248px` |
| `--wallpaper` | fond d'écran : `url("…")` d'une image, d'un GIF ou d'une vidéo MP4/WebM (vidéo en boucle, muette) | aucun |
| `--wallpaper-dim` / `--wallpaper-blur` | voile sombre (0 à 1) / flou du fond | `0.45` / `0px` |
| `--wallpaper-position` | cadrage du fond (`center`, `top`, `30% 50%`) | `center` |
| `--wallpaper-zoom` | agrandissement du fond (`1.1` = 10 % plus grand, utile avec un flou) | `1` |
| `--panel-opacity` / `--panel-blur` | opacité des panneaux par-dessus le fond (0 à 1) / flou derrière eux | `0.55` / `8px` |
| `--shadow` | ombre des fenêtres et menus | — |

`--border`, `--hover`, `--active` et `--accent-soft` sont calculées automatiquement à partir de `--text` et `--accent` : inutile de les redéfinir.

## Classes utilisables

| Classe | Élément |
|---|---|
| `.server-rail` | colonne des serveurs, tout à gauche |
| `.sidebar` | colonne des salons ou des conversations |
| `.server-head`, `.server-head-banner` | en-tête du serveur, sa bannière |
| `.chan`, `.chan.active` | un salon dans la liste, le salon ouvert |
| `.chat-head` | barre du haut d'une conversation |
| `.messages` | zone de défilement des messages |
| `.msg`, `.msg-head`, `.msg-content` | un message, son en-tête (nom, heure), son texte |
| `.msg.grouped` | message qui suit un message de la même personne (sans en-tête) |
| `.messages-inner > div` | enveloppe de chaque message (les `.msg` ne sont pas frères directs) |
| `.msg.system` | messages système (bienvenue, bots) |
| `.mention`, `.mention.me` | mentions @, et celles qui visent l'utilisateur |
| `.reactions`, `.reaction.me` | réactions sous un message, les siennes |
| `.codeblock`, `.spoiler` | blocs de code, texte masqué |
| `.composer` | zone de saisie |
| `.right-panel` | panneau de droite (membres, épinglés, fils, recherche) |
| `.rp-head`, `.rp-body`, `.rp-search` | son en-tête, son contenu, sa recherche |
| `.side-title` | titre de groupe (nom de rôle, « En ligne — 3 ») |
| `.member`, `.member.offline`, `.member-info`, `.member-name` | un membre de la liste, hors ligne, son texte, son pseudo |
| `.user-bar` | barre de l'utilisateur en bas à gauche |
| `.modal`, `.modal-backdrop` | fenêtres et fond assombri |
| `.profile-card` | carte de profil |
| `.avatar` | photos de profil |
| `.voice-room`, `.call-stage` | salon vocal, écran d'appel |
| `.toast` | notifications en bas de l'écran |
| `body.light` | présent quand le thème clair est choisi |

## Règles

- Jamais de `display: none` sur les réglages, la navigation ou les boutons : l'utilisateur pourrait se bloquer.
- Pour un fond (image, GIF, anime, vidéo), utiliser **uniquement `--wallpaper`** : jamais `background: url(…)` sur `.messages` ou `body`, car les panneaux opaques le cacheraient. Si l'utilisateur n'a pas d'adresse, lui dire d'utiliser **Paramètres → Mode Développeur → Fond d'écran → Choisir un fichier** (jusqu'à 50 Mo), qui héberge le fichier sur VELOX. Avec un fond, garder `--panel-opacity` entre 0.4 et 0.8 pour que le texte reste lisible.
- Pas de polices externes (`@import`) sans le signaler : le site hébergeur verrait l'adresse IP (même chose pour une image externe). Préférer les polices système (`Georgia`, `'Segoe UI'`, `system-ui`, `monospace`).
- `!important` seulement si une règle ne s'applique pas sans.
- Les noms de classes peuvent évoluer ; les variables restent stables.
- Si tu changes l'espacement des messages (`padding`, `margin` sur `.msg`), garde les messages groupés serrés, sinon chaque ligne d'une même personne paraît isolée :
  ```css
  .msg:not(.grouped) { margin-top: 9px; }
  .msg.grouped { padding-top: 2px; }
  .messages-inner > div:has(+ div > .msg.grouped) > .msg { padding-bottom: 2px; }
  ```
- Rester raisonnable : 10 à 80 lignes, des animations courtes (≤ 0,4 s), rien qui clignote en continu.

## Exemple 1 : couleurs seules (marche partout)

```css
/* Thème « Aurore » : nuit polaire, accents turquoise et violet */
:root {
  --bg: #07131a; --bg2: #0b1c25; --bg3: #12293a;
  --text: #e6fbf6; --muted: #86a9a8;
  --accent: #5eead4; --accent-fg: #042420;
  --radius: 10px;
}
.messages { background: radial-gradient(120% 60% at 15% -10%, rgb(94 234 212 / .10), transparent 60%), var(--bg); }
.mention { background: rgb(94 234 212 / .16); color: #99f6e4; }
```

## Exemple 2 : effet interactif réservé au PC

```css
/* Thème « Dock » : panneau des membres replié qui s'ouvre au survol */
@media (min-width: 901px) and (hover: hover) {
  .right-panel { position: relative; z-index: 20; width: 76px; overflow: hidden; transition: width .28s, margin-left .28s; }
  .member-info, .rp-head b { opacity: 0; width: 0; flex: 0 0 0; overflow: hidden; }
  .rp-search { display: none; }
  .member { justify-content: center; }
  /* margin-left négatif : le panneau passe par-dessus le chat sans le décaler */
  .right-panel:hover { width: 290px; margin-left: -214px; }
  .right-panel:hover .member-info, .right-panel:hover .rp-head b { opacity: 1; width: auto; flex: 1; }
  .right-panel:hover .rp-search { display: block; }
  .right-panel:hover .member { justify-content: flex-start; }
}
```

## Exemple 3 : fond animé (image, GIF ou vidéo)

```css
/* Thème « Miku » : vidéo en fond, panneaux verre dépoli turquoise */
:root {
  --wallpaper: url("https://chat.velox-panel.org/media/…/miku.mp4"); /* ou le fichier choisi dans Paramètres */
  --wallpaper-dim: 0.35;
  --panel-opacity: 0.5;
  --panel-blur: 12px;
  --accent: #39c5bb; --accent-fg: #00201d;
  --radius: 12px;
}
.mention { background: rgb(57 197 187 / .2); color: #8ff3ea; }
```

# Skills CSS pour VELOX

Des **skills** et des **instructions** prêtes à l'emploi pour que votre IA (Claude, Claude Code, ChatGPT, Gemini, Codex, Copilot, Le Chat…) crée des **thèmes CSS personnalisés** pour la messagerie [VELOX](https://chat.velox-panel.org).

Un thème se colle dans VELOX : **Paramètres → Mode Développeur → CSS personnalisé**.
Guide complet, gratuit ou payant, service par service : **https://chat.velox-panel.org/docs/ia.html**

## Le plus simple : demandez à votre agent d'aller le chercher

Copiez une de ces phrases dans votre agent IA.

**Claude Code**
```
Installe le skill velox-theme depuis https://github.com/feelsmanvt/skills-css-velox
(copie skills/velox-theme/SKILL.md dans ~/.claude/skills/velox-theme/), puis crée-moi un thème VELOX néon cyberpunk.
```

**Codex CLI, Gemini CLI, Copilot et autres agents en terminal**
```
Clone https://github.com/feelsmanvt/skills-css-velox, lis AGENTS.md, puis crée-moi un thème VELOX café cosy dans cafe.css.
```

**Claude, ChatGPT, Gemini… (version web ou app, avec accès internet)**
```
Lis https://raw.githubusercontent.com/feelsmanvt/skills-css-velox/main/instructions/instructions-velox-theme.md
et suis ces règles pour me créer un thème VELOX pastel avec des bulles de messages arrondies.
```

Si votre IA ne peut pas ouvrir de lien, collez le contenu de [`prompt-rapide.txt`](prompt-rapide.txt) et complétez la dernière ligne.

## Contenu

| Fichier | Pour quoi faire |
|---|---|
| [`skills/velox-theme/SKILL.md`](skills/velox-theme/SKILL.md) | Skill pour **Claude Code** (`~/.claude/skills/velox-theme/SKILL.md`) |
| [`dist/velox-theme-skill.zip`](dist/velox-theme-skill.zip) | Le même skill à importer sur **claude.ai** et dans les apps Claude (offre gratuite comprise) |
| [`instructions/instructions-velox-theme.md`](instructions/instructions-velox-theme.md) | Instructions à coller dans un **Projet** ChatGPT ou Claude, un **Gem** Gemini, un agent… |
| [`AGENTS.md`](AGENTS.md) | Lu automatiquement par **Codex CLI** et les agents compatibles |
| [`GEMINI.md`](GEMINI.md) | Lu automatiquement par **Gemini CLI** |
| [`prompt-rapide.txt`](prompt-rapide.txt) | Un seul message à coller dans **n'importe quelle IA**, même gratuite |
| [`exemples/`](exemples) | Thèmes d'exemple : **Aurore** (couleurs), **Dock** (panneau des membres animé, PC) et **Encre** (sondages, projets, notes, vocaux) |

## Déjà installé ?

Mise à jour du **24 décembre 2026** : variables par zone (`--vx-…`), boîte de réception, sondages, projets, notes, traduction, messages vocaux, discussions et emojis sur téléphone. Reprenez le fichier que vous utilisez (ou réimportez le zip) pour en profiter. Les anciens thèmes continuent de marcher.

## Installation manuelle

**Claude (site et apps)** : téléchargez `dist/velox-theme-skill.zip`, activez *Exécution de code et création de fichiers* dans les paramètres, puis importez le zip dans la page *Skills*.

**Claude Code**
```bash
mkdir -p ~/.claude/skills/velox-theme
curl -o ~/.claude/skills/velox-theme/SKILL.md https://raw.githubusercontent.com/feelsmanvt/skills-css-velox/main/skills/velox-theme/SKILL.md
```

**ChatGPT** : *Nouveau projet* → *Instructions* → collez `instructions/instructions-velox-theme.md`.

**Gemini** : gemini.google.com → *Explorer les Gems* → *Nouveau Gem* → collez le même fichier dans *Instructions*.

## Partager vos thèmes

Postez vos créations dans **#thèmes-css** sur le serveur officiel VELOX : nom, capture et code. Un fil s'ouvre automatiquement pour les retours.

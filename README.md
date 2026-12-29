<img src=".github/risoprint.webp" width="100%" alt="MINEGPT Bot Minecraft à deux modèles locaux pour la planification et l’exécution des actions. Node.js · Mineflayer · llama.cpp">

# MineGPT

MineGPT joue à Minecraft avec Mineflayer et deux petits modèles locaux sous llama.cpp. LFM3-1.7B prépare le plan et LiquidAI LFM2.5-350M exécute les gestes. Ils apprennent à partir des réponses de modèles plus grands et des journaux de leurs propres parties.

**La v2 est en chantier.** La v1 reste disponible sur la branche `v1-archive` (tag `v1-final`).

- `ROADMAP.md` · étapes H1 à H9
- `notes/harness-v2.md` · plan de la v2
- `notes/spec-v2.md` · spécification de H1
- `HANDOFF.md` · état d’avancement

## Organisation du dépôt

```text
bot/      perception, carte, interpréteur et prise de décision (Node, Mineflayer)
sim/      MineSim, serveur accéléré et scénarios synchronisés avec le bot
kb/       données Minecraft, extraits du wiki et index wiki()
teach/    modèles enseignants et scénarios
train/    entraînement supervisé, GRPO et apprentissage continu
eval/     tests en simulation et en jeu, connaissances et appels d’outils
spec/     grammaire, schémas JSON et exemples de référence
data/     données et journaux locaux exclus de Git
```

## Lancement

```powershell
.\start-game.ps1   # llama-server sur le port 8080 (models/ exclu de Git)
.\start-mc.ps1     # serveur local Minecraft 1.21.11 dans mcserver/ (exclu de Git)
```

Python utilise `.venv\Scripts\python.exe` (torch et transformers). Les dépendances Node se trouvent dans `bot/`.

## Pour aller plus loin

[M2X](https://github.com/noan-hbt/m2x) explore une autre piste avec un modèle de 3 milliards de paramètres et un simulateur en Rust.

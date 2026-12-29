<div align="center">

# 👋 Erwann Laplante

### Développeur fullstack @ Bonifay · Co-fondateur [@Orqea](https://orqea.dev) · Diplômé Epitech 2026

*Je construis des produits réels — pas des side-projects abandonnés.*
<br/>
*I build real products — not abandoned side-projects.*

<br/>

[![Portfolio](https://img.shields.io/badge/🚄_Portfolio-Voir_tous_mes_projets-f5b700?style=for-the-badge&labelColor=0d1117)](https://erwannl.github.io/portfolio/)

[![Orqea](https://img.shields.io/badge/🚀_Orqea-orqea.dev-7c3aed?style=for-the-badge&labelColor=0d1117)](https://orqea.dev)
[![Email](https://img.shields.io/badge/Contact-erwann.laplante.pro%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0d1117)](mailto:erwann.laplante.pro@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Erwann_Laplante-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0d1117)](https://www.linkedin.com/in/erwann-laplante/)
[![Profile views](https://komarev.com/ghpvc/?username=ErwannL&style=for-the-badge&color=blueviolet&labelColor=0d1117)](https://github.com/ErwannL)

</div>

---

## 🧠 En ce moment

- 💼 **Développeur fullstack chez Bonifay** — depuis septembre 2026
- 🚀 **Co-fondateur d'[Orqea](https://orqea.dev)** — un kanban branché sur toute la chaîne de dev, **en bêta ouverte**
- ⚔️ **[Ascendrya](https://ascendrya.com)** — RPG idle pixel art (web, Windows, Android), **préinscriptions ouvertes**
- 📰 **[GachaPulse](https://gachapulse.com)** — média gaming co-créé, **~3 600 visiteurs / mois**
- 📱 **gymtrack** — app Android FR/EN de suivi muscu/cardio, [APK téléchargeable](https://github.com/ErwannL/gymtrack/releases/latest/download/gymtrack-release.apk)

---

## 🎓 Formation

**Epitech Lyon — Programme Grande École (promo 2026)** · 5 ans après le bac

- 📜 **Diplôme d'Expert en Technologies de l'Information** — Bac+5, **visé par le Ministère de l'Enseignement supérieur et de la Recherche**
- 🏅 **Titre RNCP niveau 7 « Expert en ingénierie logicielle »** — reconnu par l'État, même niveau qu'un Master
- 🛠️ Une pédagogie par projets, sans cours magistraux (projets en équipe, stages en entreprise)
- 💊 Projet de fin d'études (EIP) : **PharmaXcess** (voir plus bas)

---

## ⭐ Orqea — la startup que je co-fonde

<div align="center">

[![Live](https://img.shields.io/badge/🌐_Live-orqea.dev-7c3aed?style=for-the-badge&labelColor=0d1117)](https://orqea.dev)
&nbsp;
[![Bêta](https://img.shields.io/badge/Statut-Bêta_ouverte-c026d3?style=for-the-badge&labelColor=0d1117)](https://orqea.dev)

> **Un board. Toute votre chaîne de dev derrière.**
> La carte devient du code, la CI le juge, la pull request vous attend.

<a href="https://orqea.dev"><img src="assets/orqea-board-fr.png" alt="Board Orqea avec agents IA" width="90%" /></a>

</div>

Un kanban classique branché sur vos outils (Jira, Trello, GitHub, votre modèle d'IA), construit de zéro avec mon co-fondateur. Il est en **bêta ouverte** sur **[orqea.dev](https://orqea.dev)** et on cherche ses premiers utilisateurs :

- 🔒 **Chiffrement de bout en bout** des boards (modes `serverOnly` / `twoTierStrict` / `passphraseOnly`)
- 🌐 **Temps réel** Socket.IO — drag & drop, commentaires, notifications instantanées
- 🔌 **Intégrations** GitHub · GitLab · Trello · Jira (import de tâches en quelques clics)
- 🔐 **OAuth** Google · GitHub · Discord
- 🤖 **Agents IA par carte** — « Lancer l'agent » : la carte devient du code, la CI le valide, une pull request est ouverte
- 🌍 **i18n** FR / EN sur tout le produit
- 🐳 **Déploiement Docker** — nginx (front) + Express (back) + MySQL 8, reverse-proxy WSS

**Stack :** `Node.js (ESM)` · `Express 5` · `React` · `Tailwind CSS` · `MySQL 8` · `Socket.IO` · `JWT` · `Docker Compose` · `nginx`

🧪 **Envie de tester ?** [Rejoins la bêta](https://orqea.dev) — chaque retour compte. Contact : [contact@orqea.dev](mailto:contact@orqea.dev)

---

## ⚔️ Ascendrya — un jeu du studio Kalyos

> **Un RPG idle en pixel art qui tourne dans un coin de ton écran pendant que tu fais autre chose.**

<div align="center">
<a href="https://ascendrya.com/assets/uploads/video/mwwavo630d95-site.mp4"><img src="assets/ascendrya-trailer.gif" alt="Bande-annonce d'Ascendrya" width="90%" /></a>

<sub>▶ <a href="https://ascendrya.com/assets/uploads/video/mwwavo630d95-site.mp4">Voir la bande-annonce en vidéo (avec le son)</a></sub>

[![Site](https://img.shields.io/badge/🌐_Site-ascendrya.com-f59e0b?style=for-the-badge&labelColor=0d1117)](https://ascendrya.com)
&nbsp;
[![Statut](https://img.shields.io/badge/Statut-Préinscriptions_ouvertes-22c55e?style=for-the-badge&labelColor=0d1117)](https://ascendrya.com)
</div>

Développé avec Akan et Pierre au sein de [Kalyos](https://kalyos.unicorn-geological.ts.net/), notre studio de jeux à trois :

- 🖥️ **3 plateformes** — web, Windows (exe Electron + installateur) et Android (Capacitor)
- 💾 **Mises à jour sans perte** — la CI installe l'ancienne version, sauvegarde, installe la nouvelle et vérifie que la partie est reprise
- ⚙️ **CI GitHub Actions** — tests, build et lancement réel de l'exe à chaque push
- 🌙 **Progression hors ligne**, inventaire, forge, boss, compagnons, i18n

**Stack :** `JavaScript` · `Node.js` · `Electron` · `Capacitor (Android)` · `GitHub Actions`

📱 Sortie sur le **Play Store** en préparation, **Steam** ensuite.

---

## 📰 GachaPulse — média gaming co-créé

> **Actus, guides et tier lists sur les jeux gacha mobiles.**

[![Site](https://img.shields.io/badge/🌐_Site-gachapulse.com-ef4444?style=for-the-badge&labelColor=0d1117)](https://gachapulse.com)

Co-créé avec [Antoine Fillaudeau](https://antoinefld.github.io/curriculum_vitae/) (mon co-fondateur sur Orqea) :

- 📈 **~3 600 visiteurs uniques et ~20 000 pages vues par mois**, 64 % sur mobile
- ⚡ **Rendu côté serveur** pour le SEO, analytics maison, notifications push, intégration YouTube
- 🛠️ **Panel d'administration complet** — contenus, validation, personnages, utilisateurs

**Stack :** `React 19` · `TypeScript` · `Vite` · `Fastify` · `PostgreSQL` · `Docker` · `nginx`

---

## 💡 GlowPilot — un petit projet perso pour le fun

> **Your lights. Your atmosphere.** Le pilote local-first de tes rubans LED Bluetooth, sans compte et sans cloud.

Je l'ai écrit pour remplacer l'app officielle Lotus Lantern (projet expérimental, encore plein de bugs 🐛). Je suis parti des travaux publics sur le protocole BLE des contrôleurs ELK-BLEDOM / ELK-BLEDDM, je l'ai vérifié sur du vrai matériel, puis j'ai construit une vraie app autour :

- 🎨 **Moteur de couleurs** — roue, RGB/HSV, température, calibration par appareil (gains, gamma, ordre des canaux)
- ✨ **Effets & scènes** — animations calculées, 29 effets natifs, mode musique au micro, enchaînements de scènes en boucle
- 🖥️ **Automatisation Windows** — *si `Cyberpunk2077.exe` tourne → scène Cyberpunk*, déclenchement par la lecture média, priorités, cooldowns
- ⏰ **Planification** — réveil lumineux progressif, lever et coucher de soleil, minuteur de sommeil
- 📱 **Téléphone ↔ PC** — API LAN appairée : le téléphone pilote le ruban via le PC
- 🧪 **Simulateur et mode test matériel** — tout fonctionne sans ruban, puis chaque commande se vérifie sur le vrai matériel

**Stack :** `TypeScript` · `React` · `Electron` · `Capacitor (Android)` · `Web Bluetooth` · monorepo `apps/` + `packages/`

🔗 [**github.com/ErwannL/GlowPilot**](https://github.com/ErwannL/GlowPilot)

---

## 💊 EIP — PharmaXcess

> **Rendre les médicaments accessibles 24h/24, sans file d'attente.**

Mon **projet de fin d'études Epitech** — deux briques :

- 🏧 **Un distributeur automatique** en vitrine de pharmacie — délivre des médicaments avec ou sans ordonnance via scan carte vitale + pièce d'identité
- 📱 **Une app mobile** — carte des distributeurs, click-and-collect, validation d'ordonnances, suivi de traitement, rappels de prise

**Stack :** `React Native` · `TypeScript` · `React` · `Python / Flask` · `MySQL` · `Stripe` · OCR (`OpenCV` · `PaddleOCR` · `Tesseract`)

🔗 [Repo officiel → Jessika63/PharmaXcess](https://github.com/Jessika63/PharmaXcess) · [Ma copie de travail](https://github.com/ErwannL/Epitech_repos/tree/main/tek_4/sem_7/G-EIP-700-LYN-7-1-eip-jessica.ebely)

---

## 🚀 Autres projets

### 🧠 Intelligence Artificielle

| Projet | Description | Tech |
|--------|-------------|------|
| [**NeuroSnake**](https://github.com/ErwannL/NeuroSnake) | Snake piloté par un réseau de neurones (Deep Q-Learning), A* pathfinding, évitement de pièges | Python |
| [**ConnectX**](https://github.com/ErwannL/ConnectX) | Puissance 4 avec IA — minimax, alpha-beta, réseau de neurones | Python |
| [**WordleMind**](https://github.com/ErwannL/WordleMind) | Wordle multimodes — LLM (FLAN-T5), solver par fréquence, FR/EN | Python |
| [**ThinkTacToe**](https://github.com/ErwannL/ThinkTacToe) | Morpion 3×3 / 5×5 — minimax, alpha-beta, iterative deepening | Python |
| [**AIElectivesProject**](https://github.com/ErwannL/AIElectivesProject) | Correction d'orientation d'images + OCR (Tesseract, OpenCV) | Python |
| [**Fitbit**](https://github.com/ErwannL/Fitbit) | Analyse et visualisation de données de santé Fitbit | Python |

### 🎮 Apps & Jeux

| Projet | Description | Tech |
|--------|-------------|------|
| [**ChessArena**](https://github.com/ErwannL/ChessArena) | Échecs PvP / PvE / bot contre bot — bots dont on règle la façon de réfléchir (alpha-bêta, quiescence, critères pondérés), classement Elo détaillé, PWA, Docker, **100 % de couverture de tests** | TypeScript |
| [**gymtrack**](https://github.com/ErwannL/gymtrack) | Suivi muscu/cardio FR/EN — séances live, templates, stats (PR, volume, heatmap), planification, export/import · [APK](https://github.com/ErwannL/gymtrack/releases/latest/download/gymtrack-release.apk) | React · Capacitor |
| [**Dames-la-maison**](https://github.com/ErwannL/Dames-la-maison) | Jeu de dames Android — 23 releases, CI/CD GitHub Actions | Java · HTML |

<div align="center">
  <a href="https://github.com/ErwannL/ChessArena"><img src="https://raw.githubusercontent.com/ErwannL/ChessArena/main/docs/assets/play.png" alt="ChessArena — partie contre un bot" width="80%" /></a>
</div>

<details>
<summary><b>🤖 Bots & Robotique · 🗂️ Archives Epitech</b></summary>
<br/>

| Projet | Description | Tech |
|--------|-------------|------|
| [**EpiTrelloBot**](https://github.com/ErwannL/EpiTrelloBot) | Bot Discord qui synchronise les updates Trello en temps réel | Python |
| [**RobotsElective**](https://github.com/ErwannL/RobotsElective) | Programmation de robots physiques en équipe | C++ |
| [**Epitech_repos**](https://github.com/ErwannL/Epitech_repos) | 📚 Mes projets Epitech, de la 1ʳᵉ à la 4ᵉ année | C · C++ · JS · Python · TS |

</details>

---

## 🛠️ Stack & Outils

<div align="center">

| | |
|:-:|:-:|
| **Langages** | [![Languages](https://skillicons.dev/icons?i=ts,js,python,cpp,c,cs,java,html,css&theme=dark)](https://skillicons.dev) |
| **Frontend** | [![Frontend](https://skillicons.dev/icons?i=react,angular,tailwind,flutter,figma&theme=dark)](https://skillicons.dev) |
| **Backend & Data** | [![Backend](https://skillicons.dev/icons?i=nodejs,express,mysql,postgres,mongodb,elasticsearch&theme=dark)](https://skillicons.dev) |
| **DevOps & Infra** | [![DevOps](https://skillicons.dev/icons?i=docker,nginx,githubactions,gitlab,git,linux,bash&theme=dark)](https://skillicons.dev) |

</div>

---

## 📊 GitHub

<div align="center">

<img src="assets/github-stats.svg" alt="36 repos publics · 1 379 commits publics · TypeScript, Python, JavaScript…" width="90%" />

<sub>Langages par nombre de repos publics.</sub>

</div>

---

<details>
<summary><b>🇬🇧 English version</b></summary>
<br/>

**Fullstack developer at Bonifay** (since Sept. 2026) · **Co-founder of [Orqea](https://orqea.dev)** · **Epitech graduate, class of 2026**

🎓 Epitech's 5-year *Programme Grande École*: a Master's-level degree (Bac+5) approved by the French Ministry of Higher Education, plus a state-registered level-7 (Master's) certification as a software engineering expert.

- 🚀 **[Orqea](https://orqea.dev)** — *One board. Your whole dev chain behind it.* A kanban wired to Jira, Trello, GitHub and your own AI model: the card becomes code, CI judges it, the pull request waits for you. Open beta. Node.js · Express · React · MySQL · Socket.IO · Docker.

<div align="center"><a href="https://orqea.dev"><img src="assets/orqea-board-en.png" alt="Orqea board" width="90%" /></a></div>

- ⚔️ **[Ascendrya](https://ascendrya.com)** — an idle RPG for web, Windows and Android (Electron, Capacitor, CI), made with Akan and Pierre at Kalyos, our three-person game studio. Pre-registrations open.
- 📰 **[GachaPulse](https://gachapulse.com)** — gaming media co-created with Antoine, ~3.6k visitors/month. React · Fastify · PostgreSQL.
- 💊 **PharmaXcess** — my Epitech capstone: a 24/7 medicine vending machine plus a companion mobile app.
- 💡 **GlowPilot** — fun, still-buggy side project: a local-first Bluetooth LED controller (hardware-verified BLE protocol, Windows automation, Android). Electron · React · Capacitor.
- ♟️ **ChessArena** — chess with tunable-thinking bots and a detailed Elo leaderboard, 100% test coverage.
- ⚔️ **[Ascendrya](https://ascendrya.com)** — RPG idle pixel art (web, Windows, Android), **préinscriptions ouvertes**
- 📰 **[GachaPulse](https://gachapulse.com)** — média gaming co-créé, **~3 600 visiteurs / mois**
- 📱 **gymtrack** — FR/EN Android workout tracker (React + Capacitor).
- 🧠 **AI side projects** — Deep Q-Learning Snake, Connect-4 minimax/alpha-beta, LLM-powered Wordle.

Let's connect — [LinkedIn](https://www.linkedin.com/in/erwann-laplante/) · [erwann.laplante.pro@gmail.com](mailto:erwann.laplante.pro@gmail.com)

</details>

---

<div align="center">

## 📬 On discute ?

Dev, fondateur, curieux d'Orqea, ou un projet où il faut **construire vite et propre** — écris-moi.

[![Email](https://img.shields.io/badge/✉️_Écris--moi-D14836?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0d1117)](mailto:erwann.laplante.pro@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0d1117)](https://www.linkedin.com/in/erwann-laplante/)
[![Orqea](https://img.shields.io/badge/🌐_orqea.dev-7c3aed?style=for-the-badge&labelColor=0d1117)](https://orqea.dev)

<br/>

*"Code. Ship. Repeat."*

</div>

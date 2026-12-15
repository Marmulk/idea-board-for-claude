<p align="right"><a href="README.md">English</a> · <b>Français</b></p>

<p align="center"><img src="docs/banner_fr.png" alt="Mur des idées" width="100%"></p>

<h3 align="center">Un mur d'idées que Claude tient pour toi.</h3>

<p align="center">
<b>1.</b> Tu tapes ou tu dictes une idée.&nbsp;&nbsp;
<b>2.</b> Claude la range et la relie aux autres.&nbsp;&nbsp;
<b>3.</b> Il la développe avec toi, et la suit pendant qu'il travaille sur ton projet.
</p>

<p align="center"><img src="docs/demo_fr.gif" alt="On tape une idée : Claude la range dans Combat et tire ses fils" width="100%"></p>

## Installer

Dans Claude Code :

```
/plugin marketplace add Marmulk/idea-board-for-claude
/plugin install idea-board@idea-board
```

Puis dis-lui : **« Fais-moi un mur des idées pour mon projet »**. Claude crée ton mur et te donne le lien. C'est tout.

**Avec Codex aussi.** Codex ne peut pas ouvrir le mur, mais il peut travailler avec lui par des fichiers. Dans Codex :

```
codex plugin marketplace add Marmulk/idea-board-for-claude
```

Puis installe **Idea board** dans la liste des plugins, et demande à Codex *« une planche d'inspiration pour mon idée »* ou de *« dessiner les idées de mon mur »*. Le mur donne un fichier à Codex (« Importer, exporter » dans la vue Inspirations) et importe en un clic ce que Codex a préparé.

<sub>Le mur parle français et anglais, il suit ta langue. Il faut Claude Code connecté à claude.ai, par exemple l'onglet Code de l'application Claude.</sub>

---

## Tes idées, sur un seul mur

Une zone de couleur par thème, et des fils entre les idées qui vont ensemble. Chaque carte montre où elle en est : **idée**, **à décider**, **plus tard**, **en cours**, **fait**.

![Le mur, avec les fils entre les idées](docs/board_fr.png)

## Développer une idée avec Claude

Un clic, et Claude pose le **cœur** de l'idée, **2 ou 3 variantes** avec leur taille, le **vrai choix** à faire, les **outils** adaptés à ton ordinateur, les **risques** et un **premier pas**. Choisis une variante avec **« Retenir »** et elle rejoint ton idée. Demande ensuite *« lance-la dans une nouvelle discussion »* : Claude s'y met, déjà briefé.

![Un développement fait avec Claude : les variantes à gauche, le vrai choix, les outils et le premier pas à droite](docs/develop_columns_fr.png)

## Chaque idée garde son histoire

Pendant qu'il travaille sur ton projet, Claude fait avancer les cartes et note sur chacune ce qu'il a fait, avec des captures et des paires avant / après.

<p align="center"><img src="docs/log_fr.png" alt="Un journal du travail avec une paire avant / après" width="480"></p>

---

<details>
<summary><b>Tout ce qu'il sait faire d'autre</b></summary>

<br>

- **Une vue liste**, groupée et triée, avec des filtres par état et par thème.
- **Capsules par état** : à gauche du mur, une capsule par état (en cours, à décider, idées, plus tard, fait) montre combien d’idées elle compte ; touche-la pour les lister et aller droit à une carte.
- **Un mur par projet** : touche le nom du mur pour changer de mur ou en créer un. Chaque dossier de projet a son mur : Claude en crée un quand tu lui parles d'idées dans un nouveau dossier, et l'application de bureau en donne un à chaque dossier où tu travailles avec Claude Code.

  ![La vue liste](docs/list_fr.png)
- **Les inspirations** : une troisième vue, une planche d'images de ce qui inspire le projet (jeux, personnages, histoire, lieux, art, musique), chacune avec ce qu'on en retient et reliée aux idées qu'elle a inspirées. Chaque idée affiche « Inspirée par ». Donne une idée à Claude et demande-lui une planche d'inspiration : il cherche lui-même les œuvres du genre et d'autres sources, choisit ce qu'on en retient et remplit la planche avec des images.
- **Codex et les autres assistants** : le mur s'exporte dans un fichier et importe un dossier en retour : des inspirations, ou des images pour tes idées (Codex peut les dessiner). Installé comme application, il garde le fichier à jour dans le dossier du projet et repère ce que Codex y a laissé.
- **Une fiche du projet** : ta vision, tes piliers, tes contraintes, tes goûts et tes « non » fermes. Claude la lit avant de travailler sur tes idées.
- **Une méthode** que Claude suit pour transformer une dictée en vrac en cartes propres, classer les idées (impact, effort, envie), noter les décisions, dire où en est le projet, et faire des séances de brainstorming.
- **Une boîte à outils** d'environ 250 outils pour les jeux, l'écriture, les applis, la vidéo, la musique et le dessin. Avec ton accord, Claude regarde ton ordinateur, tes logiciels et tes abonnements, et recommande ce qui te convient. Il vérifie les prix en direct, et cherche les nouveautés une fois par mois.
- **Lancer en un clic** : installe le mur comme application de bureau depuis l'app Claude (« Installer comme app »). Deux boutons ouvrent alors une nouvelle discussion dans le dossier de ton projet, ou y lancent Claude Code tout de suite.
- **Des choses à demander à Claude** : *« Écris la fiche de mon projet »*, *« Qu'est-ce que je fais ensuite ? »*, *« Où en est le projet ? »*, *« Donne-moi des idées pour le combat »*, *« Note ça pour plus tard »*.

</details>

<details>
<summary><b>Ce que le plugin exécute, et tes données</b></summary>

<br>

- **Un rappel** (hook) : à chaque message, un `echo` d'un court texte qui rappelle à Claude de regarder le mur. Il ne lit rien, n'écrit rien et ne contacte aucun serveur. Il marche sous macOS, Linux et Windows.
- **La skill** n'utilise que les outils d'artifacts claude.ai de Claude, sur ton compte, pour publier ton mur, lire et écrire sa base de données, et déposer les captures du journal. Elle ne télécharge rien et n'installe aucun paquet.
- **La page** (`board/index.html`) est du HTML, CSS et JavaScript lisible, sans script, police ni traceur externe. Installée comme application de bureau, elle ne peut lancer des programmes que si tu l'y autorises, et seulement pour ses deux boutons de lancement. Avec la même autorisation, elle liste tes dossiers de projets Claude Code (`~/.claude/projects`) pour donner un mur à chacun, et seulement si tu coches « Garder une copie à jour », elle écrit `.mur-des-idees/` dans le dossier du projet et lit ce qu'un autre assistant y a préparé.
- **Tes données** : le mur est privé. Toi seul le vois, sauf si tu le partages depuis claude.ai ; ceux avec qui tu le partages peuvent le lire mais pas le modifier. Tes idées vivent dans la base de données de ta page, sur ton compte.

Tu peux aussi installer depuis un terminal : `claude plugin marketplace add Marmulk/idea-board-for-claude`, puis `claude plugin install idea-board@idea-board`.

</details>

<p align="center"><sub>Licence MIT · <a href="LICENSE">LICENSE</a></sub></p>

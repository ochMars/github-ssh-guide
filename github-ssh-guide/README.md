# 🔐 Sécuriser sa connexion avec SSH

Un guide simple, étape par étape, pour se connecter à un serveur (ou à GitHub) avec une **clé SSH** au lieu d'un mot de passe. Tout se fait **à la main**, sans script.

## L'idée en 30 secondes

Une clé SSH, c'est **deux fichiers** :

| Fichier | Rôle | À partager ? |
|---|---|---|
| `id_ed25519` | clé **privée** (ton secret) | ❌ Jamais |
| `id_ed25519.pub` | clé **publique** (le cadenas) | ✅ Oui, on la met sur le serveur |

Le serveur garde ton cadenas. Toi seul as la clé qui l'ouvre.

---

## Étape 1 : Créer sa clé (sur ton ordinateur)

```bash
ssh-keygen -t ed25519 -C "ton-email@exemple.com"
```

- Appuie sur **Entrée** pour garder l'emplacement par défaut.
- Choisis une **phrase secrète** (passphrase) solide. Elle protège ta clé si on te la vole.

> `ed25519` est le meilleur choix aujourd'hui : rapide, sûr, simple.

Vérifie que les fichiers existent :

```bash
ls ~/.ssh
```

## Étape 2 : Mettre la clé publique sur le serveur

Le plus simple :

```bash
ssh-copy-id utilisateur@adresse-du-serveur
```

Si `ssh-copy-id` n'existe pas, fais-le à la main :

1. Affiche ta clé publique et copie-la :
   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```
2. Connecte-toi au serveur avec ton mot de passe :
   ```bash
   ssh utilisateur@adresse-du-serveur
   ```
3. Sur le serveur, crée le dossier et ouvre le fichier :
   ```bash
   mkdir -p ~/.ssh
   chmod 700 ~/.ssh
   nano ~/.ssh/authorized_keys
   ```
4. Colle la clé publique sur une nouvelle ligne, puis `Ctrl+O`, `Entrée`, `Ctrl+X`.
5. Protège le fichier :
   ```bash
   chmod 600 ~/.ssh/authorized_keys
   ```

## Étape 3 : Tester

Ouvre un **nouveau terminal** sur ton ordinateur :

```bash
ssh utilisateur@adresse-du-serveur
```

Si tu entres sans mot de passe du serveur (juste ta passphrase), c'est gagné ✅

## Étape 4 : Configurer le serveur à la main

> ⚠️ **Ne fais cette étape que si l'étape 3 fonctionne.** Sinon tu risques de t'enfermer dehors.

Sur le serveur, ouvre le fichier de configuration :

```bash
sudo nano /etc/ssh/sshd_config
```

Trouve (ou ajoute) ces lignes et mets exactement ces valeurs :

```text
PasswordAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
```

Ce que ça fait :
- `PasswordAuthentication no` : plus de connexion par mot de passe, seulement par clé
- `PermitRootLogin no` : on ne peut plus se connecter directement en `root`
- `PubkeyAuthentication yes` : les clés SSH sont autorisées

Enregistre (`Ctrl+O`, `Entrée`, `Ctrl+X`), puis vérifie qu'il n'y a pas d'erreur :

```bash
sudo sshd -t
```

Si rien ne s'affiche, c'est bon. Redémarre SSH :

```bash
sudo systemctl restart ssh
```

> Sur certains systèmes (CentOS, Fedora...), le service s'appelle `sshd` : `sudo systemctl restart sshd`.

**Important :** garde ton terminal actuel ouvert, et dans un **autre terminal** teste de te reconnecter. Si ça marche, tout est bon.

## Étape 5 : Utiliser SSH avec GitHub

Le tutoriel complet (terminal + navigateur) est ici : **[GITHUB.md](GITHUB.md)**

## Problèmes fréquents

| Message | Solution |
|---|---|
| `Permission denied (publickey)` | La clé publique n'est pas dans `authorized_keys`, ou les droits sont mauvais (`chmod 700 ~/.ssh` et `chmod 600 ~/.ssh/authorized_keys`) |
| `UNPROTECTED PRIVATE KEY FILE` | `chmod 600 ~/.ssh/id_ed25519` |
| Besoin de comprendre l'erreur | Ajoute `-v` : `ssh -v utilisateur@serveur` |

## Les règles d'or

- 🔒 Ne partage **jamais** ta clé privée (le fichier sans `.pub`).
- 🔒 Mets toujours une passphrase.
- 🔒 Supprime les clés que tu n'utilises plus (sur le serveur et sur GitHub).

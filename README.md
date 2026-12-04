# 🐙 Utiliser SSH avec GitHub

Ce tutoriel se fait en deux endroits :
- 💻 **Le terminal** (côté client, sur ton ordinateur)
- 🌐 **Le navigateur** (sur le site GitHub, à la main)

---

## Étape 1 💻 Créer la clé

```bash
ssh-keygen -t ed25519 -C "ton-email@exemple.com"
```

- **Entrée** pour garder l'emplacement par défaut (`~/.ssh/id_ed25519`)
- Choisis une **passphrase** solide

## Étape 2 💻 Charger la clé dans l'agent SSH

L'agent retient ta passphrase pour que tu ne la tapes pas à chaque fois.

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

> Sur macOS : `ssh-add --apple-use-keychain ~/.ssh/id_ed25519`

## Étape 3 💻 Copier la clé publique

Affiche-la :

```bash
cat ~/.ssh/id_ed25519.pub
```

Puis sélectionne **toute la ligne** (elle commence par `ssh-ed25519` et finit par ton email) et copie-la.

Raccourcis pour copier directement :

| Système | Commande |
|---|---|
| macOS | `pbcopy < ~/.ssh/id_ed25519.pub` |
| Linux | `xclip -sel clip < ~/.ssh/id_ed25519.pub` |
| Windows (Git Bash) | `clip < ~/.ssh/id_ed25519.pub` |

> ⚠️ Copie bien le fichier **`.pub`**, jamais la clé privée.

## Étape 4 🌐 Ajouter la clé sur GitHub (dans le navigateur)

1. Va sur [github.com](https://github.com) et connecte-toi.
2. Clique sur ta **photo de profil** (en haut à droite) → **Settings**.
3. Dans le menu de gauche, clique sur **SSH and GPG keys**.
4. Clique sur le bouton vert **New SSH key**.
5. Remplis le formulaire :
   - **Title** : un nom pour reconnaître cet ordinateur (ex. `Mon PC portable`)
   - **Key type** : `Authentication Key`
   - **Key** : colle ta clé publique
6. Clique sur **Add SSH key** (GitHub peut te demander ton mot de passe).

La clé apparaît dans la liste. ✅

## Étape 5 💻 Tester la connexion

```bash
ssh -T git@github.com
```

La première fois, SSH demande de confirmer l'empreinte de GitHub :

```text
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Vérifie que l'empreinte affichée correspond à celle de GitHub (liste officielle dans la [documentation GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints)), puis tape `yes`.

Tu dois voir :

```text
Hi ton-pseudo! You've successfully authenticated, but GitHub does not provide shell access.
```

C'est normal : GitHub ne donne pas d'accès terminal, ça confirme juste que ta clé fonctionne. ✅

## Étape 6 💻 Utiliser SSH avec Git

**Pour un nouveau projet**, clone avec l'adresse SSH :

```bash
git clone git@github.com:ton-pseudo/ton-projet.git
```

**Pour un projet déjà cloné en HTTPS**, change l'adresse :

```bash
git remote -v
git remote set-url origin git@github.com:ton-pseudo/ton-projet.git
```

Ensuite, `git push` et `git pull` utilisent ta clé SSH, sans mot de passe GitHub.

> 💡 L'adresse SSH de n'importe quel projet se trouve sur sa page GitHub : bouton vert **Code** → onglet **SSH**.

## Problèmes fréquents

| Message | Solution |
|---|---|
| `Permission denied (publickey)` | La clé n'est pas ajoutée sur GitHub, ou pas chargée : refais `ssh-add ~/.ssh/id_ed25519` puis `ssh-add -l` |
| `Could not open a connection to your authentication agent` | Lance d'abord `eval "$(ssh-agent -s)"` |
| `UNPROTECTED PRIVATE KEY FILE` | `chmod 600 ~/.ssh/id_ed25519` |
| Besoin de détails | `ssh -vT git@github.com` |

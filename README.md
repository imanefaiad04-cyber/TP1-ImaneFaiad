#  TP1 - Créer un projet Git

## Informations

* **Nom** : FAIAD
* **Prénom** : Imane
* **Module** : DevOps & Automation
* **Encadrant** : Pr. KOUISSI Mohamed

---

## Objectif

Ce TP a pour objectif de comprendre et pratiquer les commandes de base de **Git**, notamment :

* Initialisation d’un dépôt
* Suivi des fichiers
* Création de commits
* Gestion des fichiers sensibles
* Push vers GitHub

---

## Étapes réalisées

### 1. Initialisation du dépôt

```bash
git init
git status
```

-> Avant `git init`, Git affiche une erreur (pas de dépôt).
-> Après initialisation, Git indique que les fichiers sont **untracked**. 

 **Capture à ajouter ici :**

```
![git init](captures/git_init.png)
```

---

### 2. Suivre un fichier

```bash
git add cat.java
git status
```

-> Le fichier passe en **staging area** (prêt à être commit). 

**Capture à ajouter ici :**

```
![git add](captures/git_ad.png)
```

---

### 3. Premier commit

Configuration du profil Git :

```bash
git config --global user.name "Imane"
git config --global user.email "email@gmail.com"
```

Commit :

```bash
git commit -m "Mon Premier commit git"
```

-> Le fichier `cat.java` est enregistré dans Git
-> `dog.java` reste **untracked** tant qu’il n’est pas ajouté 

 **Capture à ajouter ici :**

```
![git commit](captures/premier_commit.png)
```

---

### 4. Ajouter un deuxième fichier

```bash
git add dog.java
git commit -m "Ajout dog"
git log
```

-> Vérification des commits avec `git log`
-> HEAD → master = dernière version du projet 

**Capture à ajouter ici :**

```
![git log](captures/git_log.png)
```

---

### 5. Gestion d’un fichier sensible

Création du fichier credentials :

```bash
echo "login: root" > credentials
echo "password: 1234" >> credentials
```

Ajout et commit :

```bash
git add credentials
git commit -m "add credentials"
```

Suppression :

```bash
git rm credentials
git commit -m "remove credentials"
```

-> Important : ne jamais pousser des données sensibles 

 **Capture à ajouter ici :**

```
![git credential](captures/credential.png)
```

---

### 6. Ignorer un fichier (.gitignore)

```bash
echo credentials > .gitignore
git add .gitignore
git commit -m "ignore credentials"
```

-> Git ignore maintenant ce fichier

---

### 7. Push vers GitHub

Créer un dépôt sur GitHub puis :

```bash
git remote add origin <URL>
git branch -M main
git push -u origin main
```
---

## Conclusion

Ce TP m’a permis de :

* Comprendre le cycle de vie d’un fichier Git
* Utiliser les commandes principales (add, commit, log)
* Gérer les fichiers sensibles
* Connecter Git avec GitHub

---

## Captures d’écran

--> Ajoutez ici toutes vos captures finales :

* ![git init](captures/git_init.png)
* ![git add](captures/git_ad.png)
* ![git commit](captures/premier_commit.png)
* ![git log](captures/git_log.png)
* ![git credential](captures/credential.png)
  
---

#  Pottery of the Soul

> Mini-projet Web – LSIM 2 | Technologies & Programmation Web 2025-2026

---

##  Membres du groupe

| Nom & Prénom    | Section                |
| --------------- | ---------------------- |
| Manai Safa ,Nour| Groupe  D_ |
| elhouda Marzougi|
---

##  Description du projet

**Pottery of the Soul** est une boutique e-commerce de céramiques artisanales faites à la main.  
Le site permet aux utilisateurs de parcourir des collections (mugs, bols, vases, services à thé),  
de s'inscrire, se connecter, passer des commandes et laisser des avis.

---

##  Structure du projet

```
/project-root
├── index.html          ← Page d'accueil
├── about.html          ← Page À propos
├── contact.html        ← Page avis / review
├── auth.html           ← Connexion & Inscription
├── mes-commandes.html  ← Commandes du client
├── bowl.html           ← Catalogue bols
├── vase.html           ← Catalogue vases
├── tea.html            ← Catalogue thé
├── README.md
│
├── css/
│   ├── stylee.css
│   ├── page.css
│   └── auth.css
│
├── js/
│   └── script.js       
│
├── images/
│   └── *.jpg / *.png
│
├── back/               
│   ├── config.php
│   ├── login.php
│   ├── register.php
│   ├── check_email.php
│   ├── order.php
│   ├── update_order.php
│   ├── review.php
│   ├── delete_review.php
│   ├── get_orders.php
│   └── get_products.php
│
└── database/
    └── script.sql      
```

---

##  Technologies utilisées

- **HTML5** – Structure sémantique
- **CSS3** – Fichiers externes, animations
- **JavaScript natif** – DOM, validation, AJAX (fetch)
- **PHP natif** – Backend, traitement des formulaires
- **MySQL** – Base de données (via phpMyAdmin / XAMPP)

---

##  Base de données

Nom de la BD : `pottery_soul`

| Table      | Description                             |
| ---------- | --------------------------------------- |
| `users`    | Comptes clients (inscription/connexion) |
| `products` | Catalogue de céramiques                 |
| `orders`   | Commandes (liée à users et products)    |
| `reviews`  | Avis clients                            |

---

##  Installation locale

1. Installer **XAMPP** et démarrer Apache + MySQL
2. Copier le projet dans `C:/xampp/htdocs/pottery/`
3. Ouvrir **phpMyAdmin** → onglet SQL → coller le contenu de `database/script.sql` → Exécuter
4. Ouvrir le navigateur : `http://localhost/pottery/index.html`

---

##  Fonctionnalités implémentées

- [x] Structure HTML sémantique (header, nav, section, footer)
- [x] CSS externe – cohérence graphique
- [x] JavaScript externe – manipulation DOM
- [x] Validation formulaires côté client (email, mot de passe, champs vides)
- [x] AJAX – connexion, inscription, commandes, vérification email
- [x] PHP – traitement de tous les formulaires
- [x] MySQL – SELECT, INSERT, UPDATE, DELETE
- [x] Page d'authentification (connexion + inscription)
- [x] Page commandes client

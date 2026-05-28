````md
# LAB 15 — SQLite et Android : Gestion des Étudiants

![Android](https://img.shields.io/badge/Platform-Android-green)
![SQLite](https://img.shields.io/badge/Database-SQLite-blue)
![Java](https://img.shields.io/badge/Language-Java-orange)

## 📌 Description

Ce laboratoire présente la création d’une application Android utilisant SQLite pour gérer des étudiants.

Fonctionnalités :

- ajouter un étudiant ;
- afficher les étudiants ;
- rechercher un étudiant ;
- supprimer un étudiant.

---

# 🎯 Objectifs

- utiliser SQLiteOpenHelper ;
- réaliser des opérations CRUD ;
- manipuler une base SQLite ;
- créer une interface Android simple.

---

# ⚙️ Prérequis

- Android Studio
- Java
- Android SDK

---

# 🏗 Architecture

```text
Model → Service SQLite → Interface Android
````

---

# 📚 Modèle Etudiant

Exemple :

```java
public class Etudiant {

    private int id;
    private String nom;
}
```

---

# 🗄 SQLiteOpenHelper

Création base :

```java
public class DBHelper extends SQLiteOpenHelper {

    public DBHelper(Context context) {

        super(context, "ecole.db", null, 1);
    }
}
```

---

# 📋 Création Table

```sql
CREATE TABLE etudiant (

    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nom TEXT
);
```

---

# ➕ Insertion Étudiant

```java
ContentValues values = new ContentValues();

values.put("nom", nom);

db.insert("etudiant", null, values);
```

---

# 🔍 Affichage Étudiants

```java
Cursor c = db.rawQuery(
"SELECT * FROM etudiant",
null
);
```

---

# ❌ Suppression

```java
db.delete(
"etudiant",
"id=?",
new String[]{String.valueOf(id)}
);
```

---

# 📱 Interface Android

Boutons :

* Ajouter
* Chercher
* Supprimer

Composants :

* EditText
* Button
* TextView

---
<img width="185" height="334" alt="image" src="https://github.com/user-attachments/assets/8da1ab8b-f58f-4443-a2b0-7dbe24c93189" />


# ✅ Résultat Attendu

* insertion SQLite réussie ;
* affichage des étudiants ;
* suppression fonctionnelle ;
* CRUD opérationnel.

---
<img width="109" height="199" alt="image" src="https://github.com/user-attachments/assets/c4a85f73-b120-4dd0-807a-601bc800ecb1" />


# 📚 Concepts Appris

* SQLite Android
* SQLiteOpenHelper
* CRUD
* Cursor
* Android UI

---

# ⚠️ Bonnes Pratiques

* fermer les Cursor ;
* utiliser paramètres SQL ;
* éviter requêtes non sécurisées ;
* séparer logique métier et UI.

---

# 👨‍💻 Auteur

Ayoub Laafar — EMSI Marrakech

```
```

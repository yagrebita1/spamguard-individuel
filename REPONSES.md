# Réponses du TP — SpamGuard (API Locale & API Hébergée)

- **Étudiant :** YAKAWA GREGOIRE BIHINA
- **Établissement / Classe :** SUP'PTIC Yaoundé — ITT3 - IR (Informatique Réseau)

---

## Partie 1 — Configuration et tests avec l'API en local
- **Adresse locale & accès réseau :** configuration de l'URL locale (`http://10.0.2.2:<port>/` sur émulateur ou `http://<IP_PC>:<port>/` sur téléphone physique connecté au même Wi-Fi) dans `RetrofitClient`.
- **Sécurité réseau en local (`AndroidManifest.xml` / `network_security_config.xml`) :** autorisation du trafic HTTP local (`usesCleartextTraffic="true"` ou configuration réseau locale) uniquement pendant les tests en local, avec la permission `INTERNET`.
- **Flux d'analyse (`POST /api/analyser`) :** envoi du message saisi par l'utilisateur (`RequeteAnalyse`), réception de la réponse JSON (`ReponseAnalyse`) et affichage du résultat (spam ou fiable, pourcentage de confiance et conseil).
- **Tests effectués en local :** vérification des réponses HTTP et gestion des erreurs quand le serveur local était arrêté ou que l'adresse IP/port était mauvais.

---

## Partie A — Tableau des routes de l'API (`https://spamguard.sikapal.org/`)

| Méthode | Route | Rôle | Données envoyées / Paramètres | Réponse attendue |
|---|---|---|---|---|
| `GET` | `/api/sante` | Vérifier si le serveur est en ligne et disponible | Aucun | JSON avec l'état du serveur (ex. `statut: "ok"`) |
| `POST` | `/api/analyser` | Analyser un message pour savoir si c'est un spam | Corps JSON avec le texte du message (`RequeteAnalyse`) | Résultat d'analyse (`ReponseAnalyse` : spam/fiable, score de confiance, etc.) |

---

## Partie B — Passage à l'API hébergée sur téléphone physique
- Changement de l'URL dans `RetrofitClient` vers l'API hébergée en HTTPS : `https://spamguard.sikapal.org/`.
- Suppression de la configuration HTTP locale (`usesCleartextTraffic` / `networkSecurityConfig`) dans `AndroidManifest.xml`, en gardant `<uses-permission android:name="android.permission.INTERNET" />`.
- Application testée directement sur mon téléphone physique sans lancer de serveur sur le PC.
- Captures d'écran prises sur le téléphone :
  - Pastille verte (`Serveur en ligne`)
  - Pastille rouge (`Serveur hors ligne` en mode avion)

---

## Partie C — Intégration de `/api/sante` en architecture MVVM
- **Modèle (`EtatServeur`)** : récupère l'état renvoyé par `/api/sante`.
- **Réseau (`ApiService` & `RetrofitClient`)** : route `@GET("api/sante") Call<EtatServeur> verifierEtatServeur();` et client Retrofit en HTTPS.
- **Repository (`AnalyseRepository`)** : lance l'appel asynchrone avec `.enqueue(...)` et met à jour un `LiveData<Resultat<EtatServeur>>` (`CHARGEMENT`, `SUCCES`, `ERREUR`).
- **ViewModel (`AnalyseViewModel`)** : expose `getEtatServeur()` et appelle `verifierServeur()`.
- **Vue (`MainActivity`)** : observe seulement le `LiveData` du ViewModel et met à jour `chipServeur` (aucun appel Retrofit directement dans l'Activity).

---

## Partie D — Tableau des scénarios d'erreur

| # | Situation testée | Méthode appelée | Ce qui s'est passé | Pourquoi |
|---|---|---|---|---|
| 1 | Téléphone en mode avion + lancement de l'appel | `onFailure` | L'app affiche que le serveur est hors ligne (`UnknownHostException` / `ConnectException`). | Sans réseau mobile ni Wi-Fi, le téléphone ne peut pas envoyer la requête sur Internet. |
| 2 | Faute de frappe dans le nom de domaine | `onFailure` | Échec de connexion (`UnknownHostException`). | Le téléphone ne trouve pas l'adresse du serveur parce que le nom de domaine n'existe pas. |
| 3 | URL mise en `http://` au lieu de `https://` | `onFailure` | La requête est bloquée ou échoue (`IOException` / blocage cleartext). | Android bloque par défaut les connexions `http://` non sécurisées, et le serveur attend du `https://`. |
| 4 | Mauvais chemin dans `ApiService` (`api/sant`) | `onResponse` (`isSuccessful() == false`) | Le serveur répond avec une erreur `404` (`Not Found`). | On arrive bien à joindre le serveur, mais la route `api/sant` n'existe pas chez lui. |
| 5 | Envoi d'un texte avec seulement des espaces (`"   "`) | `onResponse` (`isSuccessful() == false`) | Le serveur renvoie une erreur `400` / `422` et refuse l'analyse. | La requête arrive bien à l'API, mais le backend rejette le message parce qu'il est vide une fois les espaces retirés. |

---

## Questions de compréhension

1. **Pourquoi respecter l'architecture MVVM (sans appel Retrofit dans `MainActivity`) ?**
   Pour séparer l'interface graphique de la logique réseau, éviter que l'écran se bloque ou perde son état quand on tourne le téléphone, et garder un code plus propre et facile à maintenir.

2. **Quelle est la différence entre `onFailure` et `onResponse` avec `response.isSuccessful() == false` dans Retrofit ?**
   `onFailure` arrive quand la requête n'a même pas pu joindre le serveur (pas d'Internet, mauvaise adresse, pas de HTTPS). `onResponse` avec `isSuccessful() == false` veut dire que le serveur a bien reçu la demande, mais qu'il a renvoyé une erreur HTTP comme `404` ou `400`.

3. **Pourquoi passer en `https://` et retirer `usesCleartextTraffic` en production ?**
   Pour chiffrer les données envoyées sur Internet et éviter que quelqu'un puisse lire ou modifier les messages analysés sur le réseau.

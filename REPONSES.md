# Réponses du TP — SpamGuard (API Locale & API Hébergée)

- **Étudiant :** YAKAWA GREGOIRE BIHINA
- **Établissement / Classe :** SUP'PTIC Yaoundé — ITT2B (Groupe 4), spécialité Informatique Réseau (IR)

---

## Partie 1 — Configuration et tests avec l'API en local
- **Adresse locale & accès réseau :** configuration de l'URL locale (ex. `http://10.0.2.2:<port>/` sur émulateur Android ou `http://<IP_PC>:<port>/` sur appareil physique connecté au même réseau local) dans `RetrofitClient`.
- **Sécurité réseau en développement local (`AndroidManifest.xml` / `network_security_config.xml`) :** autorisation explicite du trafic HTTP non chiffré (`android:usesCleartextTraffic="true"` ou règle `networkSecurityConfig` dédiée à l'hôte local) uniquement pour les tests en environnement local, tout en conservant `<uses-permission android:name="android.permission.INTERNET" />`.
- **Flux d'analyse (`POST /api/analyser`) :** envoi du message saisi par l'utilisateur (`RequeteAnalyse`), réception de la réponse JSON (`ReponseAnalyse`) et affichage du verdict (spam / fiable), du pourcentage de confiance et du conseil associé.
- **Vérifications effectuées en local :** contrôle des logs/réponses HTTP, gestion des erreurs de connexion lorsque le serveur local n'était pas démarré ou que l'adresse IP/port était incorrect.

---

## Partie A — Tableau des routes de l'API (`https://spamguard.sikapal.org/`)

| Méthode | Route | Rôle | Données envoyées / Paramètres | Réponse attendue |
|---|---|---|---|---|
| `GET` | `/api/sante` | Vérifier la disponibilité et l'état de santé du serveur | Aucun | Objet JSON indiquant l'état du serveur (ex. `statut: "ok"`) |
| `POST` | `/api/analyser` | Analyser un message pour détecter s'il s'agit d'un spam / arnaque | Corps JSON contenant le texte du message (`RequeteAnalyse`) | Résultat d'analyse (`ReponseAnalyse` : indicateur spam/fiable, score de confiance, etc.) |

---

## Partie B — Passage à l'API hébergée sur téléphone physique
- Configuration de `RetrofitClient` avec l'URL HTTPS de production : `https://spamguard.sikapal.org/`.
- Retrait de la configuration HTTP local non chiffré (`usesCleartextTraffic` / `networkSecurityConfig`) dans `AndroidManifest.xml`, tout en conservant `<uses-permission android:name="android.permission.INTERNET" />`.
- Application testée et validée de manière autonome sur téléphone physique (sans serveur local sur le PC).
- Captures d'écran prises sur téléphone physique :
  - Pastille verte (`Serveur en ligne`)
  - Pastille rouge (`Serveur hors ligne` en mode avion)

---

## Partie C — Intégration de `/api/sante` en architecture MVVM
- **Modèle (`EtatServeur`)** : encapsule l'état retourné par `/api/sante`.
- **Réseau (`ApiService` & `RetrofitClient`)** : déclaration de `@GET("api/sante") Call<EtatServeur> verifierEtatServeur();` et client Retrofit configuré en HTTPS.
- **Repository (`AnalyseRepository`)** : exécute l'appel asynchrone `.enqueue(...)` et expose un `LiveData<Resultat<EtatServeur>>` (`CHARGEMENT`, `SUCCES`, `ERREUR`).
- **ViewModel (`AnalyseViewModel`)** : expose l'état observable à la vue (`getEtatServeur()`) et déclenche `verifierServeur()`.
- **Vue (`MainActivity`)** : observe uniquement le `LiveData` du ViewModel et met à jour `chipServeur` (aucun appel `Retrofit` ni `OkHttp` directement dans l'Activity).

---

## Partie D — Tableau des scénarios d'erreur

| # | Situation testée | Callback Retrofit | Comportement / Exception observée | Explication |
|---|---|---|---|---|
| 1 | Téléphone en mode avion + appel | `onFailure` | `UnknownHostException` / `ConnectException` | Aucune interface réseau active ; la requête ne peut pas partir vers Internet. |
| 2 | Faute de frappe dans le nom de domaine | `onFailure` | `UnknownHostException` | Échec de résolution DNS : le domaine n'existe pas. |
| 3 | URL en `http://` au lieu de `https://` | `onFailure` / `IOException` | Blocage cleartext ou échec de connexion / redirection | Android bloque par défaut le trafic HTTP clair et le serveur cible attend du HTTPS. |
| 4 | Chemin erroné dans `ApiService` (`api/sant`) | `onResponse` (`isSuccessful() == false`) | Réponse HTTP `404` (`Not Found`) | Le serveur est joint, mais l'endpoint demandé n'existe pas. |
| 5 | Texte composé uniquement d'espaces (`"   "`) | `onResponse` (`isSuccessful() == false`) | Réponse HTTP `400` / `422` (selon validation API) | La requête atteint l'API, qui rejette un message vide après `.trim()`. |

---

## Questions de compréhension

1. **Pourquoi respecter l'architecture MVVM (sans appel Retrofit dans `MainActivity`) ?**
   Cela sépare l'affichage (UI) de la logique réseau et des données, évite les fuites mémoire liées au cycle de vie de l'Activity, facilite la maintenance et permet de conserver l'état lors des changements de configuration.

2. **Quelle est la différence entre `onFailure` et `onResponse` avec `response.isSuccessful() == false` dans Retrofit ?**
   `onFailure` se produit lorsqu'aucune réponse HTTP valide n'a pu être reçue (panne réseau, DNS introuvable, timeout, erreur TLS/cleartext). `onResponse` indique que le serveur a bien répondu au niveau réseau, mais avec un code HTTP d'erreur (ex. `400`, `404`, `500`) lorsque `isSuccessful()` est `false`.

3. **Pourquoi passer en `https://` et retirer `usesCleartextTraffic` en production ?**
   HTTPS chiffre les échanges entre l'application et le serveur, garantit l'authenticité du serveur et protège les messages analysés contre l'interception ou la modification sur le réseau.

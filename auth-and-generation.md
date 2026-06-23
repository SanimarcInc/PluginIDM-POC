# Connexion & génération de document

[← Accueil](./index.md)

Cette page décrit, au niveau des **API publiques Infor ION / IDM**, comment l'add-in s'authentifie
et comment il produit un document. L'implémentation vit côté **back-end .NET 10** ; le front ne
manipule jamais de secret.

## Authentification (Infor ION API, OAuth 2.0)

L'add-in s'appuie sur le framework **ION API**. La configuration de connexion correspond au fichier
de credentials **`.ionapi`** d'Infor : identifiant de tenant, `client_id`/`client_secret`, URL de
base ION API, URL d'autorisation et chemins de token (`authorize`, `token`, `revoke`), URL de
redirection, et, pour les comptes de service, des clés d'accès/secret.

Deux flux OAuth selon le contexte :

### 1. Compte de service (Resource Owner) — non interactif

Pour l'exécution automatisée. Le back-end fait un `POST` `application/x-www-form-urlencoded` sur
l'URL de token, authentifié en `Basic` (client id/secret), avec un corps :

```
grant_type=password&username=<clé d'accès>&password=<clé secrète>
```

Le renouvellement utilise `grant_type=refresh_token`.

### 2. Login interactif (Authorization Code) — utilisateur

Pour la connexion d'un utilisateur. Le back-end construit l'URL d'autorisation ; le front ouvre la
page de login Infor via l'**Office Dialog API**, récupère le `code` après redirection, puis le
back-end l'échange contre un token (`grant_type=authorization_code`).

> Dans le plugin VSTO d'origine, ce login interactif passait par un navigateur embarqué WebView2.
> En web add-in, l'équivalent est l'**Office Dialog API**.

### Utilisation du token

Chaque appel aux services IDM porte l'en-tête `Authorization: Bearer <access_token>`. Le back-end
surveille l'expiration (`expires_in`) et rafraîchit le token en amont. Les échanges sont en
**TLS 1.2+**.

## Génération de document

Le principe : **le client envoie le modèle + les données, le serveur IDM fait le rendu** et
renvoie le document.

1. **Requête** — un JSON décrit l'entrée : un objet `input` contenant un `template` (le document
   Word, encodé en base64) et un `data` (le content file XML, encodé en base64), plus un nom de
   fichier de sortie.
2. **Appel** — `POST` sur l'endpoint IDM de distribution :
   - moderne : `api/distribution/v1/retrieve/multipart` (réponse `multipart/form-data`)
   - hérité : `api/distribution/v1/retrieve/stream` (réponse `application/octet-stream`)

   avec `Content-Type: application/json`, `Accept-Encoding: gzip, deflate`, l'en-tête `Bearer`,
   et un timeout configurable.
3. **Réponse** — le document binaire est extrait (partie `file` du multipart, décompressé si
   gzip).
4. **Validation** — on vérifie la signature **`%PDF`** en tête de fichier ; sinon, le contenu est
   traité comme une erreur (ex. session expirée) et le message est extrait pour l'utilisateur.
5. **Aperçu** — le PDF est présenté à l'utilisateur.

### Adaptation web pour l'aperçu

Le plugin VSTO ouvrait le PDF avec le lecteur par défaut de Windows (accès fichier local). Un
Office Web Add-in **n'a pas** cet accès. À la place, le PDF revenu du back-end est affiché **dans
un dialogue/onglet** (par ex. via un blob dans une visionneuse intégrée) ou proposé en
téléchargement. C'est l'unique adaptation notable de ce flux.

---

*Les endpoints et formats ci-dessus relèvent des API Infor ION/IDM publiquement documentées. Ce
projet les consomme ; il ne redistribue aucun code Infor.*

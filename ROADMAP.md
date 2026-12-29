# ROADMAP — Woo FB Tracking Server-Side

> Feuille de route produit de l'extension publique `SOYOO974/woo-meta-tracking-server-side` (version actuelle : `v2.3.4`).
> Pour l'historique détaillé des releases et la procédure de publication PUC v5.6, voir [`docs/architecture/03-releases-and-backlog.md`](docs/architecture/03-releases-and-backlog.md).

---

## 1. Prochaines Releases & Corrections

- [x] **v2.3.4** — Délégation du wrapper `window.fbq` vers `window.fbq.callMethod` dès initialisation de `fbevents.js`, alignement `window.fbq.push` / `window._fbq` (zéro `CONFLICTING_VERSIONS`) et journalisation des appels tableau legacy : débloque l'envoi navigateur (`https://www.facebook.com/tr/`) de tous les événements AJAX post-chargement (`AddToCart`, `Lead` modales).
- [x] **v2.3.3** — Garde-fou anti-scrapers sur CAPI `AddToCart` (`GET ?add-to-cart=` sans `Referer` interne valide, `Sec-Fetch-Site: none|cross-site` ou cookie JS `wfbt_js=1`), détection étendue bots/headless/Client Hints `Sec-CH-UA` + `HEAD`/prefetch et isolation `data-nowprocket` de `wfbt_js`.
- [x] **v2.3.2** — Protection stricte contre le préfixe `wfbt_concord_cookie_name` vide en JS/PHP 8, exclusion des cookies internes et normalisation téléphonique E.164 ARCEP Océan Indien / DOM / Métropole (rejet `''` des `08` et numéros invalides).
- [x] **v2.3.1** — Alignement de `Meta_Api::get_customer_type()` sur `wc_get_is_paid_statuses()` pour les statuts logistiques personnalisés post-paiement.
- [x] **v2.3.0** — `Purchase` sécurisé (`key_is_valid` + statut payé), Advanced Matching Pixel limité au checkout, `external_id` SHA-256 unifié, horodatage `fbc` au clic réel, segmentation `customer_type` (`new`/`returning`) et traductions `fr_FR` complètes.
- [ ] **Wording admin RGPD (`unknown` vs `denied`)** — Corriger le libellé d'interface « Annuler l'événement (CNIL stricte) » pour refléter fidèlement le comportement effectif (seul `denied` bloque CAPI ; `unknown` est transmis).
- [ ] **Recette d'alignement `content_ids` inter-extensions** — Vérifier la parité 100 % entre `\WFBT\Product_Id::get()` (mode `auto`) et le filtre `soyoo_meta_catalog_content_id` exposé par `woo-meta-catalog-feed-soyoo` (y compris variations sans SKU propre).

---

## 2. Backlog & Idées Produit

- [ ] **Suivi EMQ & segmentation `customer_type`** — Documenter dans l'onglet admin le guide de création de la conversion personnalisée Meta « Purchase où `customer_type = new` » et son usage dans Advantage+.
- [ ] **Mode CNIL strict optionnel pour `_fbp` serveur** — Prévoir un toggle explicite si un durcissement réglementaire impose de bloquer le dépôt de `_fbp` first-party serveur pour les visiteurs `unknown` (aujourd'hui autorisé par décision produit assumée).
- [ ] **Diagnostic automatisé ratio ATC / IC dans l'admin** — Ajouter un indicateur d'alerte dans le panneau Diagnostics 30 j si le ratio `AddToCart` serveur / navigateur dépasse `1.2x` (signe de trafic robot résiduel ou règle `robots.txt` manquante sur `/*add-to-cart=*`).
- [ ] **Pistes volontairement écartées (ne pas réintroduire)** — Cookies 400 j (hors plafond CNIL 13 mois et inefficace sous ITP), cross-device stitching SQL par email, minoration du CA des clients existants ou événement `NewCustomerPurchase`.

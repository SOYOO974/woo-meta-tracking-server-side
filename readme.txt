=== Woo FB Tracking Server-Side ===
Contributors: SOYOO
Tags: woocommerce, meta, facebook, pixel, capi, server-side, tracking, conversions api, hpos, rgpd
Requires at least: 5.8
Tested up to: 6.7
Requires PHP: 7.4
Stable tag: 2.3.4
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Tracking hybride WooCommerce pour Meta (Pixel Navigateur fbq + Conversions API CAPI v21.0), 100% conforme RGPD (Bannière native Woo Gads & Concord) et compatible HPOS.

== Description ==

Ce plugin transforme le suivi e-commerce WooCommerce pour Meta en une architecture hybride native :
* **Pixel Navigateur (`fbq`)** : PageView, ViewContent, AddToCart (AJAX), InitiateCheckout et Purchase.
* **Conversions API CAPI v21.0 (Server-Side)** : Envoi asynchrone sécurisé du Purchase, AddToCart et InitiateCheckout via WooCommerce Action Scheduler, insensible aux bloqueurs de publicité (AdBlockers) et aux restrictions de cookies (ITP iOS Safari).
* **Déduplication parfaite à 100%** : Strict partage des mêmes identifiants `eventID` (`order_{id}`, `atc_*`, `ic_*`) entre le front-end et le serveur.
* **Conformité RGPD Multi-Bannières** : Reconnaissance automatique de la bannière native Woo Gads (`woo_gads_consent`) et de Concord, avec activation à chaud sans rechargement de page et annulation sécurisée en cas de refus.
* **WooCommerce HPOS (High-Performance Order Storage)** : Déclaration de compatibilité et utilisation exclusive des méthodes CRUD de l'objet `$order`.
* **Normalisation E.164 ARCEP (Océan Indien, DOM & Métropole)** : Conversion automatique des préfixes La Réunion / Mayotte (`0692`, `0693`, `0262`, `0263`, `0639`, `0269` -> `262`), DOM (`590`, `594`, `596`) et France métropolitaine (`33`) avant hachage SHA-256, avec rejet strict des numéros spéciaux `08` et formats invalides.
* **Mises à jour automatiques** : Détection et installation transparente des nouvelles versions depuis les releases GitHub.

== Installation ==

1. Téléversez le dossier du plugin dans le répertoire `/wp-content/plugins/woo-fb-tracking-server-side`.
2. Activez l'extension via le menu 'Extensions' de WordPress.
3. Rendez-vous dans **WooCommerce > Meta Tracking** pour renseigner votre Pixel ID et votre Jeton d'accès CAPI.

== Changelog ==

= 2.3.4 =
* **Correctif wrapper `window.fbq` pour les événements AJAX post-chargement (`fbevents.js`)** : dans `initMetaPixel()`, le wrapper d'instrumentation délègue désormais vers `window.fbq.callMethod.apply(window.fbq, arguments)` dès que `typeof window.fbq.callMethod === 'function'`, avec repli sur `_orig_fbq.apply(this, arguments)` uniquement tant que `fbevents.js` n'est pas encore initialisé. Débloque l'envoi navigateur vers `https://www.facebook.com/tr/` de tous les événements `fbq('track', ...)` déclenchés en AJAX après le chargement initial (`AddToCart` AJAX WooCommerce, `Lead` sur modales de devis, événements personnalisés), qui restaient auparavant empilés dans `queue` alors que `window.wfbtEventsLog` les enregistrait comme envoyés.
* **Alignement `window.fbq.push` / `window._fbq` et journalisation des appels tableau** : réassignation de `window.fbq.push = window.fbq` et `window._fbq = window.fbq` après la copie des propriétés propres de `_orig_fbq`, assurant la prise en charge de la syntaxe `_fbq.push(...)` et supprimant l'avertissement interne `CONFLICTING_VERSIONS` de `fbevents.js`. Prise en charge propre dans `window.wfbtEventsLog` des appels legacy passant un tableau en 1er argument.

= 2.3.3 =
* **Garde-fou anti-scrapers CAPI `AddToCart` sur requêtes HTTP `GET` directes (`?add-to-cart=`)** : tout ajout au panier déclenché via HTTP `GET` direct est désormais bloqué côté CAPI s'il ne présente pas à la fois un `Referer` interne valide (même domaine que `home_url()` / `site_url()`, extensible via `wfbt_internal_referer_hosts`), une métadonnée `Sec-Fetch-Site` cohérente (rejet de `none` et `cross-site` utilisés par `page.goto()` headless) et le cookie technique d'exécution JS `wfbt_js=1` (empêchant un crawler HTTP sans JS de réutiliser un `_fbp` généré côté serveur). Les ajouts `POST` (formulaires produits, `wc-ajax=add_to_cart`, Store API) et les clics humains internes ne sont pas impactés. Filtre d'extension `wfbt_direct_get_add_to_cart_capi_block_reason`.
* **Détection étendue des bots, scrapers & navigateurs headless (`is_bot_request`)** : rejet des requêtes `HEAD`/`OPTIONS` et `prefetch`/`preview`, des User-Agents vides/courts (`< 24` car.), des templates `Mozilla/4.0`, des scrapers déguisés `Mozilla/5.0 (compatible; ...)` sans moteur de rendu (`AppleWebKit`/`Gecko`/`Trident`/`Presto`), des outils d'automatisation/scraping (`Playwright`, `Puppeteer`, `Selenium`, `WebDriver`, `Cypress`, `Electron/`, `Apify`, `Scrapfly`, `DataForSEO`, `Screaming Frog`, `WhatsApp/` preview, `CFNetwork/`, `Dalvik/`...) et des fuites Client Hints `Sec-CH-UA: "HeadlessChrome"`, tout en préservant 100 % des navigateurs mobiles et in-app (`Instagram`, `FB_IAB`/`FBAN`, `Pinterest`, `TikTok`, `LinkedInApp`).
* **Isolation `data-nowprocket` du cookie technique `wfbt_js=1`** : le drapeau JS léger est placé dans sa propre balise `<script data-nowprocket data-no-optimize="1" data-cfasync="false">` en amont du Pixel principal afin que WP Rocket (*Delay JS*) ne le diffère jamais.

= 2.3.2 =
* **Protection stricte contre le préfixe de cookie de consentement vide (`wfbt_concord_cookie_name`)** : lorsqu'une chaîne vide `""` était enregistrée dans `wp_options` (sites utilisant la bannière native `woo_gads_consent`), `cName.indexOf("")` en JS et `stripos($cookie_name, "")` en PHP 8 matchaient 100 % des cookies du domaine, déclenchant à tort le Pixel sur tout cookie tiers valant `"true"` ou forçant `_wfbt_consent = 'denied'` sur tout cookie tiers valant `"false"`. Le plugin applique désormais un repli systématique vers `'concord'`, normalise l'option à l'enregistrement (`sanitize_concord_cookie_name`), protège le décodage URI et exclut explicitement les cookies techniques internes (`woo_gads_consent`, `wfbt_js`, `_fbp`, `_fbc`, `wfbt_fbc`, `wfbt_fbclid`) de la boucle Priorité 2.
* **Normalisation téléphonique E.164 ARCEP étendue (Océan Indien, DOM & Métropole)** : `Meta_Api::format_phone_e164()` reconnaît désormais l'intégralité des préfixes Océan Indien (`0692`, `0693`, `0262`, `0263` La Réunion et `0639`, `0269` Mayotte -> `262...` quel que soit le pays `FR`/`RE`/`YT`), les préfixes DOM (`0690`/`0691`/`0590` -> `590`, `0696`/`0697`/`0596` -> `596`, `0694`/`0594` -> `594`), les mobiles métropolitains `0[67]` saisis avec une adresse `RE`/`YT` (`33...`), les notations `+33(0)...` / `+262(0)...` / espaces insécables UTF-8, et rejette proprement (`''`) les numéros spéciaux `08` ainsi que toute chaîne invalide avant hachage SHA-256.

= 2.3.1 =
* **Détection client `new` / `returning` sur statuts logistiques post-paiement** : `Meta_Api::get_customer_type()` interroge désormais les statuts payés dynamiques WooCommerce via `wc_get_is_paid_statuses()` (avec repli défensif sur `processing` et `completed`) au lieu d'une liste figée `wc-processing` / `wc-completed`. Les acheteurs récurrents dont la commande précédente est en statut logistique payé (`ready-for-pickup`, `in-transit`, `shipped`, etc.) sont correctement qualifiés en `returning` dans le Pixel et Meta CAPI.

= 2.3.0 =
* **Purchase navigateur sécurisé** : sur la page de remerciement, le Pixel n'envoie Purchase que si la clé de commande de l'URL est valide (`key_is_valid`) et que la commande est payée ou dans un statut déclencheur CAPI. Plus de Purchase pour une commande tierce (ID deviné) ni pour une commande en échec ou impayée, qui gonflait le ROAS affiché. Une commande encore en attente au retour de passerelle est envoyée par le CAPI seul (même `event_id`).
* **Advanced Matching Pixel** : `fbq('init')` reçoit les identifiants client hachés SHA-256 (email, téléphone E.164, nom, ville, code postal, pays, `external_id`) sur le checkout et la page de remerciement uniquement (pages jamais servies par le cache Edge). Hachage et normalisation identiques au CAPI.
* **external_id haché** : l'ID client WooCommerce est désormais envoyé haché SHA-256, identique côté Pixel et CAPI.
* **Horodatage fbc corrigé** : le cookie `wfbt_fbc` conserve la date réelle du clic publicitaire (`fb.1.{clic}.{fbclid}`) au lieu de la date de commande, que Meta signalait comme fbc modifié.
* **Segmentation nouveau / client existant** : méta HPOS `_wfbt_customer_type` (`new` / `returning`, d'après les commandes payées antérieures par ID client ou email) et paramètre personnalisé `customer_type` sur le Purchase Pixel et CAPI. Utilisable dans une conversion personnalisée Meta. La valeur de la commande n'est jamais modifiée.
* **Diagnostics** : colonne Client (Nouveau / Existant) dans l'audit des 20 dernières commandes et KPI « Part de nouveaux clients » sur 30 jours.
* **Traductions** : toutes les chaînes v2.2.0 à v2.3.0 traduites en français.

= 2.2.1 =
* **Correctif AddToCart CAPI gonflé (robots)** : les robots (crawlers SEO, Google Shopping, aperçus de liens) qui suivaient les liens `?add-to-cart=ID` des grilles produits déclenchaient un AddToCart serveur, car un `_fbp` était généré côté serveur pour chaque requête. Les ajouts provenant de robots (User-Agent filtré, extensible via le filtre `wfbt_is_bot_request`) et les ajouts programmatiques (cron, WP-CLI, REST hors Store API, admin hors AJAX, restauration de panier abandonné `wcf_ac_token`) ne sont plus suivis du tout.
* **Consentement pour AddToCart et InitiateCheckout CAPI** : envoi annulé uniquement sur refus explicite (`denied`). L'absence de réponse ou la fermeture de la bannière (`unknown`) laisse partir l'événement serveur (choix assumé, plus permissif que le Pixel navigateur). Purchase suit la même règle.
* **Signal navigateur obligatoire** : le CAPI AddToCart exige le cookie technique `wfbt_js` (posé par le script inline, même si `fbevents.js` est bloqué) ou un cookie `_fbp`.
* **Anti-doublon serveur** : un seul CAPI AddToCart par produit/variation et par session toutes les 10 minutes.
* **event_source_url** : permalien du produit quand le referer est absent ou correspond à la page d'accueil.
* **Journalisation diagnostique** : chaque capture AddToCart journalise la méthode, le type de requête, le consentement, la présence de `_fbp` / `wfbt_js` / `woo_gads_consent`, le referer et le User-Agent, ainsi que la raison de tout non-envoi.

= 2.2.0 =
* **Architecture Hybride Complète Server-Side (CAPI AddToCart & InitiateCheckout)** : Envoi asynchrone sécurisé de `AddToCart` et `InitiateCheckout` directement vers Meta Conversions API (Graph API v21.0) via WooCommerce Action Scheduler (`Background_Processor::schedule_payload`), éliminant définitivement les pertes d'ajouts au panier dues aux bloqueurs de publicité (AdBlockers / uBlock Origin), aux pannes réseau ou aux restrictions ITP Safari iOS.
* **Déduplication Parfaite 1:1 Client/Serveur** : Chaque événement `AddToCart` serveur partage rigoureusement le même `event_id` (`atc_{cart_item_key}_{ts}`) avec le `eventID` du Pixel navigateur `fbq`. `InitiateCheckout` partage le même `event_id` déterministe basé sur le hash du panier (`ic_{hash}`). Meta fusionne automatiquement les deux flux sans aucun doublon de volume ni de chiffre d'affaires.
* **Résilience Anti-AdBlocker Avancée (`extract_request_user_data`)** : Lorsque le Pixel navigateur est bloqué (absence de `_fbp`), le plugin génère et dépose automatiquement un identifiant first-party standard `_fbp` (`fb.1.{time}.{rand}`) et résout l'IP client réelle même sous Cloudflare Enterprise (`HTTP_CF_CONNECTING_IP`). Cela garantit que CAPI dispose des paramètres d'Event Match Quality (EMQ) requis pour valider les événements sans rejet HTTP 400.
* **File d'Attente Pré-Consentement Persistante (`sessionStorage`)** : Les ajouts au panier réalisés avant l'interaction avec la bannière de consentement sont désormais persistés dans le `sessionStorage` (`wfbt_pending_consent_atc`), assurant leur rejeu immédiat lors du consentement même si le client a changé de page.
* **Extraction Universelle des Boutons de Boucles & Carrousels Thèmes (Woodmart / KidShow)** : Regex automatique `/[?&]add-to-cart=(\d+)/` et `quantity=(\d+)` sur l'attribut `href` des boutons AJAX personnalisés sans `data-product_id` (ex: blocs carrousels `/home-2/`).
* **Harmonisation Catalogue Meta (`Product_Id`)** : Alignement strict du format des Content IDs (SKU, WooCommerce Product ID, gla_ID, fb_wc) sur l'ensemble de l'entonnoir (ViewContent, AddToCart, InitiateCheckout, Purchase) en Pixel et en CAPI. Ajout de `Product_Id::get_view_content_type()` pour la gestion fine des produits variables et simples.
* **Options de Configuration & Diagnostics CAPI** : Nouvelles options d'activation CAPI (`wfbt_enable_capi_atc`, `wfbt_enable_capi_ic`), reflétées en direct dans la grille de diagnostics pré-vol.

= 2.1.1 =
* **Résilience absolue AddToCart multi-chemins** : Détection et élimination des goulets d'étranglement identifiés sur les thèmes modernes (Comptoir de Cambaie / `_cpd`) avec requêtes fetch custom, boutons sticky mobiles (`mobile-bar`), et modales quick-view.
* **Endpoint de repli serveur asynchrone (`?wc-ajax=wfbt_pending_atc`)** : Interrogation immédiate de la session WooCommerce dès que les fragments ne transportent pas `wfbt_atc` (thèmes tiers, bypass de fragments), garantissant la restitution de l'événement exact construit côté serveur avec ses content_ids alignés.
* **Protection anti-concurrence des fragments** : `inject_add_to_cart_fragment()` sanctuarise la file de session en ne consommant les événements que lors d'un ajout réel dans la même requête PHP (`$added_in_current_request`). Neutralise formellement l'aspiration accidentelle de la file par les requêtes passives de rafraîchissement (`cart-fragments.js` / `get_refreshed_fragments`) et les modifications de quantité in-drawer (`cpd_update_cart`).
* **Bypass du cache Edge (Cloudflare Enterprise / Rocket.net) sur ajouts POST** : Dépôt d'un cookie first-party court `wfbt_has_pending_atc` lors des ajouts classiques avec rechargement (produits variables). Le script JS client détecte le cookie au chargement même si le HTML est servi par le cache Cloudflare Edge et récupère l'événement en attente via l'endpoint dédié.
* **Filtrage des faux ajouts programmatiques** : Les événements `added_to_cart` déclenchés par les steppers de quantité du tiroir panier (`.cart-drawer`, `.cd-row`, `is-updating`) sont proprement ignorés sans générer de faux signaux.
* **File d'attente pré-consentement AddToCart** : Si un internaute ajoute un produit au panier avant d'avoir interagi avec la bannière de consentement, l'événement est conservé en mémoire (`wfbtPendingConsentAtc`) et rejoué dès que le consentement est accordé (`initMetaPixel`).
* **Déduplication stricte d'InitiateCheckout** : Mémorisation du `cart_hash` dans `sessionStorage` (`wfbt_ic_tracked_{cart_hash}`) et passage d'un `eventID` déterministe. Élimine formellement le sur-comptage lors des rechargements de `/commande/`, des retours d'Alma / passerelles 3DS et des erreurs de validation de formulaire.
* **Traçabilité des sources dans les logs et la barre de débogage** : Étiquetage explicite de la source de chaque événement AddToCart (`fragment`, `endpoint`, `page_render`, `endpoint_cache_bypass`, `dom`) consigné dans `window.wfbtEventsLog` et affiché sous forme de badge visuel dans la barre de débogage admin.

= 2.1.0 =
* **AddToCart fiable sur toutes les pages** : capture serveur via le hook `woocommerce_add_to_cart` (formulaire classique des fiches produits, wc-ajax, admin-ajax des thèmes type Woodmart). L'événement est restitué via les fragments AJAX ou au rechargement de page, avec la variation exacte, la quantité et la valeur.
* **Correspondance catalogue Meta** : nouveau réglage « Format des Content ID » (SKU, ID produit, gla_ID Google for WooCommerce, format Facebook for WooCommerce) appliqué de façon identique à ViewContent, AddToCart, InitiateCheckout et Purchase (Pixel + CAPI). Corrige le taux de correspondance catalogue à 0 %.
* **ViewContent produits variables** : envoi des ID de variations (les articles réels du catalogue) et du tableau `contents`.
* **Purchase** : ajout de `content_ids` côté Pixel et CAPI.
* **Alignement automatique avec Woo Meta Catalog Feed SOYOO** : nouveau mode « Automatique » (par défaut) qui délègue le content_id au flux catalogue via le filtre `soyoo_meta_catalog_content_id` (repli sur la logique SKU du flux si le filtre n'est pas encore exposé). Contrôle d'alignement en direct dans les réglages (échantillon de 5 produits, tracking vs `g:id` du flux).

= 2.0.9 =
* **Désactivation par Défaut de la Barre de Débogage** : L'option « Activer la barre de débogage flottante pour les administrateurs » (`wfbt_enable_debug_bar`) est désormais décochée par défaut pour garantir une interface front-end nette et sans pastille intrusive lors de la navigation des administrateurs.
* **Déclenchement On-Demand Résilient (`?wfbt_debug=1`)** : Même lorsque la barre permanente est désactivée dans les réglages, les administrateurs et testeurs peuvent l'afficher à tout moment à chaud en ajoutant `?wfbt_debug=1` dans l'URL.

= 2.0.8 =
* **Garde Pré-Vol Données Client CAPI (Anti-Erreur 400)** : Contrôle systématique de la présence d'au moins un identifiant direct (`em`, `ph`, `fbp`, `fbc`, `external_id`) avant tout appel HTTP vers Meta Graph API v21.0. Élimine définitivement les erreurs HTTP 400 (subcode 2804050 : "Vous n’avez pas ajouté suffisamment de données de paramètres d’informations client pour cet évènement"), le statut d'échec et les faux e-mails d'alerte sur les commandes sans contact. Les commandes incomplètes sont désormais marquées avec le statut explicite `Ignored (Insufficient Customer Data)`.
* **Enrichissement Event Match Quality (`external_id`)** : Transmission du Customer ID WooCommerce (`$order->get_customer_id()`) dans le paramètre CAPI `external_id` pour maximiser le score de correspondance des événements d'achat.
* **Simplification RGPD & Suppression du Mode Anonymisé Invalide** : Suppression du choix "requête anonymisée" qui vidait `user_data` et provoquait le rejet Meta. En cas de refus explicite des cookies marketing, la transmission CAPI est immédiatement et proprement annulée (`Ignored (Consent Denied)`), assurant le respect strict des recommandations CNIL et le zéro rejet API.
* **Synchronisation Précise du Consentement Front-End** : Affinement de la détection JS lors de la validation du panier distinguant l'accord explicite (`granted`), le refus explicite sur bannière active (`denied`) et l'absence d'interaction ou de bannière (`unknown`), évitant les blocages indus.
* **Interface Réglages & Tableau de Bord Épurés** : Nettoyage des options de configuration, actualisation de la tuile pré-vol RGPD et des libellés de KPIs d'audit.

= 2.0.7 =
* **Résolution Universelle des Autorisations d'Accès (403)** : Interception dynamique des droits via le filtre natif WordPress `user_has_cap`. Tout compte utilisateur possédant `manage_options` (administrateurs, super-administrateurs, comptes agence) se voit attribuer en mémoire les capacités `manage_woocommerce` et `view_woocommerce_reports`, garantissant un accès instantané et sans erreur 403 à la page `admin.php?page=wfbt-settings` et au menu parent WooCommerce, indépendamment des anomalies ou filtres de base de données.
* **Détection Dynamique de Capacité Admin** : Méthode `Admin_Settings::get_capability()` adaptée pour renvoyer `manage_woocommerce` si disponible, avec repli immédiat sur `manage_options`.
* **Rattachement Menu Sécurisé** : Repli automatique sous le menu `Réglages` (`options-general.php`) si le parent WooCommerce n'est pas encore présent dans la hiérarchie admin.
* **Sauvegarde Réglages Résiliente** : Filtre `option_page_capability_wfbt_settings_group` aligné pour autoriser la validation via `options.php` pour tout administrateur ou gestionnaire de boutique.

= 2.0.6 =
* **Support Natif Multi-Bannières de Consentement (Woo Gads + Concord)** : Détection et asservissement automatiques au cookie first-party `woo_gads_consent` (bannière native du plugin `woo-gads-tracking-server-side`) avec parsing de la charge JSON (`marketing: true|false`).
* **Activation Front-End à Chaud** : Écouteur d'événement immédiat sur le bouton d'acceptation `#woo-gads-btn-accept` et sur l'événement `woo_gads_consent_updated` pour initialiser le Pixel Meta sans rechargement de page.
* **Cascade de Consentement Hybride PHP & JS** : Priorité 1 à la bannière native Woo Gads (`woo_gads_consent`), Priorité 2 à Concord et aux préfixes de cookies personnalisés, avec repli sécurisé et respect strict des modes anonymisé / blocage.
* **Tableau de Bord & Barre de Débogage Enrichis** : Détection visuelle de la bannière Woo Gads dans les réglages, ligne d'inspection en direct du cookie `woo_gads_consent` dans le tableau de bord de diagnostics et affichage de la source du consentement (`GRANTED (woo_gads)` / `GRANTED (concord)`) dans la barre de débogage flottante.
* **Internationalisation (i18n)** : Modèle maître .pot, fichiers .po et binaires .mo français mis à jour.

= 2.0.5 =
* **Résolution Définitive de l'Accès Administrateur (403 Permission Denied)** : Auto-réparation proactive des droits WooCommerce (`wfbt_ensure_admin_capabilities`) sur le hook `init`. Rétablit automatiquement les capacités `manage_woocommerce` et `view_woocommerce_reports` pour les administrateurs du site (`manage_options`) victimes de désynchronisation de rôles.
* **Standardisation du Menu d'Administration (Priorité 20)** : Alignement strict sur les recommandations WooCommerce et la structure éprouvée du plugin Google Ads (`add_submenu_page( 'woocommerce', ... )` à priorité 20).
* **Redirection de Sécurité & Sauvegarde Réglages** : Redirection transparente des anciens accès `/options-general.php` vers `/admin.php` et filtre `option_page_capability_wfbt_settings_group` garantissant la sauvegarde sans blocage pour tous les profils habilités.

= 2.0.4 =
* **Tableau de Bord Exécutif de Diagnostics** : Refonte totale du 2ème onglet « Diagnostics » avec grille d'état pré-vol (identifiants Meta, architecture HPOS/Action Scheduler, RGPD Concord, débogueur).
* **Barre de Débogage Flottante Front-End** : Inspecteur interactif repliable en bas à droite pour les administrateurs et gestionnaires de boutique (`wfbt_enable_debug_bar` ou `?wfbt_debug=1`). Capture et affiche en direct le flux des événements `fbq` (`PageView`, `ViewContent`, `AddToCart`, `InitiateCheckout`, `Purchase`), le consentement Concord et les cookies publicitaires. Inclut la simulation de clics Meta en 1 clic (`?fbclid=`).
* **Inspecteur de Cookies Navigateur en Direct** : Détection instantanée côté admin des cookies de session active `concord`, `_fbp` et `_fbc` avec lien de test direct.
* **Vérification de Santé Meta Graph API (v21.0)** : Interrogation directe de l'API Graph Meta pour contrôler le nom du Dataset, la disponibilité et la date du dernier événement reçu.
* **KPIs HPOS sur 30 Jours & Histogramme SVG Natif 14 Jours** : Mesure de performance sans impact front-end (taux de succès CAPI, taux de capture `_fbp`, taux d'attribution clics Meta `_fbc`, volume de commandes) et graphique dynamique pur SVG (zéro librairie JS externe).
* **Internationalisation (i18n)** : Fichiers .pot, .po et binaire .mo français 100% synchronisés.

= 2.0.3 =
* **Guide Déroulant en Accordéon & Clarté Optimale** : Refonte de l'onglet Tutoriel en accordéon avec volets fermés par défaut et boutons « Tout déplier / Tout replier ».
* **Détail Exhaustif du Tunnel Meta CAPI** : Explication pas-à-pas de l'assistant Meta avec choix exclusif de l'événement « Acheter » (Purchase) et tableau complet des cases à cocher (Event ID dédupliqué, cookies fbp/fbc, IP/UA, E.164 Réunion/France).
* **Génération Token CAPI** : Instructions détaillées pour le token Dataset Quality API et alternatives Utilisateur système.
* **Internationalisation (i18n)** : Fichiers .pot, .po et binaire .mo français 100% à jour.

= 2.0.2 =
* **Correctif Autorisations Admin (Settings)** : Résolution de l'erreur « Désolé, vous n’avez pas l’autorisation d’accéder à cette page ». Prise en charge dynamique des rôles administrateurs (`manage_options`) et gestionnaires de boutique (`manage_woocommerce`), avec repli automatique sous Réglages si `manage_woocommerce` est indisponible.
* **Priorité du Menu Admin** : Enregistrement différé à la priorité 50 sur le hook `admin_menu` pour garantir l'initialisation complète de l'arborescence WooCommerce.

= 2.0.1 =
* **Tutoriel & Guide Pas à Pas** : Refonte intégrale du 3ème onglet avec 5 étapes numérotées, liens directs cliquables vers le Gestionnaire d'événements Meta, Paramètres d'entreprise et Pixel Helper.
* **Consentement RGPD Anonymisé par Défaut** : L'option « Envoyer une requête anonymisée » est désormais sélectionnée par défaut lors de l'installation et en cas de refus des cookies marketing (transmission du montant, devise, IDs produits et eventID sans aucune PII, sans cookies publicitaires et sans IP/UA).
* **Internationalisation (i18n)** : Traduction française intégrale synchronisée (.pot, .po, .mo compilé).

= 2.0.0 =
* **Architecture Hybride Native** : Intégration du Pixel Navigateur (`fbq`) combiné à la Meta Conversions API (Graph API v21.0).
* **Déduplication 100%** : Partage de l'identifiant unique `eventID: 'order_' + orderId` entre le navigateur et le serveur.
* **Conformité RGPD Concord Cookie Banner** : Asservissement du Pixel et de CAPI au consentement marketing, avec détection dynamique en direct sans rechargement de page.
* **Normalisation Téléphonique E.164 Réunion** : Nettoyage et formatage spécifique des préfixes réunionnais (`0692`, `0693`, `0262` -> `+262`) et métropolitains (`+33`).
* **Compatibilité HPOS Intégrale** : Bannissement des fonctions `_post_meta` au profit de l'API CRUD native de `WC_Order`.
* **Diagnostics & Audit** : Tableau des 20 dernières commandes avec détection en temps réel des cookies `_fbp`, `_fbc`, badge de consentement Concord et bouton de renvoi instantané.
* **Mises à jour GitHub** : Intégration de Plugin Update Checker v5.6 pour les mises à jour automatiques via les GitHub Releases.

= 1.0.0 =
* Version initiale : Envoi asynchrone du Purchase vers Meta Conversions API via Action Scheduler.

# Audit SEO – Les Bûcherons (les-bucherons.fr)

**Date :** 23 avril 2026  
**Auditeur :** Claude Code  
**Site audité :** https://les-bucherons.fr  
**Secteur :** Barbier / Coiffeur homme – Bordeaux (33000)

---

## Résumé exécutif

| Catégorie | Note | Priorité |
|---|---|---|
| SEO On-page | ⚠️ Moyen | Haute |
| SEO Technique | ⚠️ Moyen | Haute |
| SEO Local | ✅ Bon | Moyenne |
| Présence sociale | ✅ Bon | Basse |
| Contenu & mots-clés | ❌ Faible | Haute |
| Profil de liens entrants | ⚠️ Moyen | Moyenne |

**Score global estimé : 55 / 100**

Les Bûcherons bénéficient d'une bonne réputation locale (4,9 / 5 sur 137+ avis) et d'une présence sur les principales plateformes de réservation. Cependant, le site web présente plusieurs lacunes SEO critiques : title tag de la page d'accueil non optimisé, site inaccessible aux crawlers, absence de données structurées vérifiées, et contenu trop mince pour se positionner sur les requêtes de longue traîne.

---

## 1. Informations générales sur l'établissement

| Champ | Valeur |
|---|---|
| Nom officiel | Les Bûcherons – Barbier & Co |
| Adresse | 19 Rue des Caperans, 33000 Bordeaux |
| Téléphone | +33 6 63 35 73 82 |
| Email | info@les-bucherons.fr |
| Horaires | Mar 11h–19h · Mer–Sam 9h30–19h |
| Gérant | Jérôme Gangneux |
| SIREN | 900 412 156 |
| Création | 2 juin 2021 |

---

## 2. Présence en ligne (inventaire)

| Plateforme | URL | État |
|---|---|---|
| Site web | les-bucherons.fr | ✅ En ligne (403 sur crawl automatique) |
| Instagram | @lesbucherons.fr | ✅ Actif – 2 312 abonnés |
| Facebook | facebook.com/p/Les-bucherons-100078005146716 | ✅ Présent |
| Planity (réservation) | planity.com/les-bucherons-33000-bordeaux | ✅ Actif |
| Fresha (réservation) | fresha.com/lvp/les-bucherons-rue-des-caperans-bordeaux | ✅ Actif |
| Pages Jaunes | pagesjaunes.fr (SIRET 90041215600011) | ✅ Présent |
| FNC.fr | fnc.fr | ✅ Présent |
| iCoiffeur | icoiffeur.fr | ✅ Présent |
| Coiffeur.tel | coiffeur.tel | ✅ 137 avis – 4,9 / 5 |
| Annuaire entreprises | annuaire-entreprises.data.gouv.fr | ✅ Présent |

---

## 3. SEO On-page

### 3.1 Title tags

| Page | Title actuel | Analyse |
|---|---|---|
| Accueil | `Home - Les Bûcherons – Barbier & Co` | ❌ "Home" est un mot générique, gaspille l'espace le plus précieux du titre |
| À Propos | `À Propos - Les Bûcherons – Barbier & Co` | ⚠️ "À Propos" peu descriptif, sans mot-clé |
| L'équipe | `L'équipe - Les Bûcherons – Barbier & Co` | ⚠️ Sans mot-clé local |
| Nous contacter | `Nous contacter - Les Bûcherons – Barbier & Co` | ⚠️ Sans mot-clé géographique |

**Recommandations title tags :**

```
Accueil  → "Barbier à Bordeaux | Coupe & Barbe Homme – Les Bûcherons"
À Propos → "Notre Histoire | Les Bûcherons – Barbier Bordeaux Centre"
L'équipe → "Nos Barbiers Experts à Bordeaux | Les Bûcherons"
Contact  → "Prendre RDV – Barbier Bordeaux | Les Bûcherons"
```

### 3.2 Meta descriptions

Aucune meta description n'est visible dans les résultats de recherche Google ; le moteur génère des extraits automatiques à partir du contenu de la page. C'est un signal fort que les meta descriptions sont absentes ou vides.

**Impact :** taux de clic (CTR) réduit sur les SERPs, Google choisissant des extraits parfois peu attrayants.

### 3.3 Hiérarchie des titres (H1–H3)

Non vérifiable directement (403 sur le crawl), mais la structure WordPress classique génère :
- Un seul H1 par page ✅ (attendu)
- Des H2 pour les sections ✅ (à vérifier)

**À vérifier manuellement** : présence d'un seul H1 pertinent sur chaque page, contenant le mot-clé principal (ex. "Barbier Bordeaux").

### 3.4 Images et attributs alt

Le site référence des photos (Instagram, photos salon), mais :
- Les attributs `alt` ne sont pas indexés par les crawlers tiers visibles.
- Aucune image du site n'apparaît dans Google Images pour les requêtes "barbier bordeaux".

**Recommandation :** nommer les fichiers de façon descriptive (`barbier-bordeaux-les-bucherons.jpg`) et renseigner l'attribut `alt` de chaque image.

---

## 4. SEO Technique

### 4.1 Accessibilité aux crawlers

| Test | Résultat |
|---|---|
| HTTP → HTTPS | ✅ Présumé (domaine .fr moderne) |
| Code de retour (crawler) | ❌ 403 Forbidden – bloque les bots |
| Indexation Google | ✅ Pages présentes dans l'index (Home, À Propos, L'équipe, Contact) |

**Problème critique :** le serveur renvoie un code HTTP 403 aux user-agents non-navigateurs. Si Googlebot est affecté, cela empêche la réindexation des pages mises à jour. À vérifier dans Google Search Console → "Inspection d'URL".

### 4.2 robots.txt

Non accessible via crawl automatique. À vérifier manuellement sur `les-bucherons.fr/robots.txt`.

**Risque :** une directive `Disallow: /` ou des règles trop restrictives pourraient bloquer Googlebot.

### 4.3 Sitemap XML

Non détecté. L'absence de sitemap ralentit la découverte des nouvelles pages par Google.

**Recommandation :** générer `sitemap.xml` (via Yoast SEO si le site est sous WordPress) et le soumettre dans Google Search Console.

### 4.4 Données structurées (Schema.org)

Aucune donnée structurée détectée dans les résultats de recherche (pas de rich snippet visible). Pour un barbier local, les types Schema.org prioritaires sont :

```json
{
  "@context": "https://schema.org",
  "@type": "HairSalon",
  "name": "Les Bûcherons – Barbier & Co",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "19 Rue des Caperans",
    "addressLocality": "Bordeaux",
    "postalCode": "33000",
    "addressCountry": "FR"
  },
  "telephone": "+33663357382",
  "email": "info@les-bucherons.fr",
  "openingHoursSpecification": [
    {"@type": "OpeningHoursSpecification", "dayOfWeek": "Tuesday", "opens": "11:00", "closes": "19:00"},
    {"@type": "OpeningHoursSpecification", "dayOfWeek": ["Wednesday","Thursday","Friday","Saturday"], "opens": "09:30", "closes": "19:00"}
  ],
  "priceRange": "€€",
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.9",
    "reviewCount": "137"
  }
}
```

### 4.5 Mobile-friendliness

Non mesurable directement. Le site étant WordPress (présumé), un thème responsive est probable. À vérifier avec [Google Mobile-Friendly Test](https://search.google.com/test/mobile-friendly).

### 4.6 Core Web Vitals

Données non disponibles publiquement. À consulter dans Google Search Console → "Expérience" → "Core Web Vitals".

**Risques courants pour les sites WordPress de petites entreprises :**
- LCP (Largest Contentful Paint) > 2,5 s si images non optimisées
- CLS (Cumulative Layout Shift) > 0,1 si polices chargées en FOIT/FOUT
- INP (Interaction to Next Paint) > 200 ms si plugins lourds

---

## 5. SEO Local

### 5.1 Google Business Profile (GBP)

| Élément | État |
|---|---|
| Fiche GBP présente | ✅ Présumé (avis Google visibles) |
| Note | ✅ 4,9 / 5 |
| Nombre d'avis | ✅ 137+ |
| Photos | ⚠️ 1 photo indexée sur coiffeur.tel – nombre total inconnu |
| Posts GBP | ❓ Non vérifié |
| Q&A | ❓ Non vérifié |
| Catégorie principale | ❓ À vérifier ("Barbier" vs "Salon de coiffure") |
| Services détaillés | ❓ Non vérifié |

**Recommandations GBP :**
- Ajouter au minimum 10 photos (extérieur, intérieur, équipe, résultats)
- Publier un post GBP par semaine (promo, avant/après, actualité)
- Répondre à tous les avis (positifs et négatifs)
- Activer la prise de rendez-vous directement depuis GBP (lien Planity/Fresha)
- Renseigner les attributs spéciaux : "accès PMR", "paiement CB", "WiFi", etc.

### 5.2 Cohérence NAP (Name / Address / Phone)

| Plateforme | Nom | Adresse | Téléphone |
|---|---|---|---|
| Site web | Les Bûcherons – Barbier & Co | 19 Rue des Caperans, 33000 Bordeaux | +33 6 63 35 73 82 |
| Planity | Les Bucherons | 19 Rue des Caperans, 33000 Bordeaux | +33 5 33 89 50 39 ⚠️ |
| Coiffeur.tel | Les Bucherons | Bordeaux | Non vérifié |
| Facebook | Les bucherons | Bordeaux | Non vérifié |

**Problème détecté :** le numéro de téléphone diffère entre le site web (+33 6 63 35 73 82) et Planity (+33 5 33 89 50 39). Cette incohérence NAP nuit au Local Pack de Google.

**Action immédiate :** harmoniser le numéro sur toutes les plateformes.

**Problème orthographique :** "Les Bucherons" (sans accent) vs "Les Bûcherons" (avec accent) selon les plateformes. Standardiser sur "Les Bûcherons – Barbier & Co".

### 5.3 Mots-clés locaux ciblés

| Requête | Volume estimé | Position actuelle |
|---|---|---|
| barbier bordeaux | Élevé | ❓ Non mesurée |
| barbier bordeaux centre | Moyen | ❓ Non mesurée |
| coiffeur homme bordeaux | Élevé | ❓ Non mesurée |
| barber shop bordeaux | Moyen | ❓ Non mesurée |
| barbier bordeaux rue caperans | Faible | ❓ Non mesurée |
| coupe homme bordeaux | Moyen | ❓ Non mesurée |
| taille barbe bordeaux | Moyen | ❓ Non mesurée |

**Recommandation :** configurer Google Search Console pour suivre les positions sur ces requêtes.

---

## 6. Présence sociale

| Plateforme | Indicateur | Évaluation |
|---|---|---|
| Instagram (@lesbucherons.fr) | 2 312 abonnés | ✅ Bon |
| Instagram | Publications régulières (reels, posts) | ✅ Actif |
| Facebook | Page présente | ⚠️ Activité inconnue |

**Recommandations :**
- Ajouter le lien `les-bucherons.fr` en bio Instagram (actuellement `@lesbucherons.fr` suggère que le lien est présent, à confirmer)
- Partager les avis 5 étoiles Google en stories/posts
- Utiliser les hashtags locaux : `#barbierbordeaux #bordeaux #barber #barbershop`

---

## 7. Contenu et mots-clés

### 7.1 Structure actuelle du site

Le site comprend 4 pages :
1. Accueil
2. À Propos
3. L'équipe
4. Nous Contacter

**Manques identifiés :**
- Aucune page de service détaillée (coupe homme, taille barbe, rasage traditionnel, soins)
- Aucun blog / actualités
- Aucune page FAQ
- Aucune page "Tarifs"
- Aucune galerie photo dédiée (hors Instagram)
- Aucun contenu vidéo intégré

### 7.2 Pages recommandées à créer

| Page | Mot-clé cible | Priorité |
|---|---|---|
| /services/coupe-homme-bordeaux | "coupe homme bordeaux" | Critique |
| /services/taille-barbe-bordeaux | "taille barbe bordeaux" | Critique |
| /services/rasage-traditionnel | "rasage traditionnel bordeaux" | Haute |
| /tarifs | "tarif barbier bordeaux" | Haute |
| /galerie | "photos barbier bordeaux" | Haute |
| /faq | "barbier bordeaux questions" | Moyenne |
| /blog | contenu éditorial local | Moyenne |

---

## 8. Profil de liens entrants (Backlinks)

| Source | Type | Qualité |
|---|---|---|
| Planity.com | Annuaire métier | ✅ Bonne (DA élevé) |
| Fresha.com | Annuaire métier | ✅ Bonne (DA élevé) |
| PagesJaunes.fr | Annuaire local | ✅ Bonne |
| FNC.fr | Annuaire métier | ⚠️ Moyenne |
| Coiffeur.tel | Annuaire métier | ⚠️ Moyenne |
| iCoiffeur.fr | Annuaire métier | ⚠️ Moyenne |

**Backlinks manquants à rechercher :**
- Presse locale bordelaise (SudOuest.fr, 20minutes Bordeaux)
- Blogs lifestyle Bordeaux
- Influenceurs locaux (partenariats Instagram → lien site)
- Office de tourisme Bordeaux Métropole
- Associations commerçants du quartier Saint-Pierre / Caperans

---

## 9. Plan d'action prioritaire

### 🔴 Critique – À corriger immédiatement

1. **Harmoniser le numéro de téléphone** sur toutes les plateformes (Planity vs site web)
2. **Corriger le title tag de la page d'accueil** : remplacer "Home - Les Bûcherons – Barbier & Co" par "Barbier à Bordeaux | Coupe & Barbe Homme – Les Bûcherons"
3. **Vérifier l'accessibilité Googlebot** : inspecter URLs dans Google Search Console et corriger le 403 si Googlebot est bloqué
4. **Vérifier robots.txt** : s'assurer qu'il ne bloque pas les crawlers légitimes

### 🟠 Haute – Dans les 30 jours

5. **Ajouter des meta descriptions** sur toutes les pages (150–160 caractères, avec appel à l'action)
6. **Implémenter Schema.org LocalBusiness / HairSalon** (voir JSON-LD section 4.4)
7. **Générer et soumettre un sitemap.xml** dans Google Search Console
8. **Créer des pages de service individuelles** (coupe homme, taille barbe, rasage)
9. **Ajouter une page Tarifs** avec les prix des prestations
10. **Optimiser les images** : nommage descriptif + attributs alt renseignés

### 🟡 Moyenne – Dans les 90 jours

11. **Compléter le Google Business Profile** : +10 photos, posts hebdomadaires, répondre aux avis
12. **Créer une galerie photo** sur le site
13. **Homogénéiser le nom** "Les Bûcherons – Barbier & Co" sur toutes les plateformes
14. **Lier Instagram au site web** (lien en bio + balise `rel="me"`)
15. **Vérifier les Core Web Vitals** et corriger les problèmes LCP/CLS/INP

### 🟢 Basse – Improvements continus

16. **Démarrer un blog** : articles "Comment choisir son barbier à Bordeaux", "Tendances coupe homme 2026", etc.
17. **Construire des backlinks** locaux (presse, influenceurs, associations)
18. **Mettre en place un FAQ Schema** pour apparaître dans les rich snippets Google
19. **Configurer Google Analytics 4** et Google Search Console si pas encore fait
20. **Créer des campagnes Google Ads locales** (search + display) pour compléter le référencement organique

---

## 10. Outils recommandés

| Outil | Usage | Coût |
|---|---|---|
| Google Search Console | Suivi positions, erreurs d'indexation, Core Web Vitals | Gratuit |
| Google Analytics 4 | Suivi trafic et conversions | Gratuit |
| Google Business Profile | Gestion fiche établissement | Gratuit |
| PageSpeed Insights | Mesure Core Web Vitals | Gratuit |
| Yoast SEO (WordPress) | Gestion title/meta/sitemap | Freemium |
| Semrush / Ahrefs | Suivi mots-clés et backlinks | Payant |
| Schema Markup Validator | Validation données structurées | Gratuit |

---

*Audit réalisé sur la base des données publiquement disponibles en avril 2026. Les métriques de performance technique (Core Web Vitals, GSC) nécessitent un accès aux outils propriétaires Google pour être mesurées précisément.*

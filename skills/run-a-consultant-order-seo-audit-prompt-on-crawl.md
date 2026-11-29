---
name: Run a consultant-order SEO audit prompt on crawl data
description: >-
  Use this when auditing an existing website's SEO with a strong model: give it
  a crawl export, the Search Console Pages report and PageSpeed tests, and get
  one prioritised table of proven issues with page counts, real URLs and exact
  CMS fixes, plus the data gaps the audit can't see.
---

Feed a strong model three data exports and one long prompt, and get back a prioritised SEO audit table. Every issue comes with a page count, a real URL and the exact fix for your CMS. The prompt works through the site in the order a consultant would: business first, then crawl and indexing, internal links, on-page, speed, schema, trust, and the gaps the data can't fill.

The source posted it for Gemini 4 Neon, but the prompt doesn't depend on that model. It's in French. An English translation (added, not in source) comes first and the French original follows word for word.

## Inputs
- `<YOUR_SITE>`, what you sell and to whom, the CMS, and the countries and languages.
- A crawl of the site with two exports: pages (HTTP code, indexability, title, meta description, H1, canonical, depth, inbound internal links, response time) and internal links. The source uses CrawlObserver. Screaming Frog or Sitebulb give the same columns. (added, not in source) Turn on JavaScript rendering if the site builds its links in JavaScript.
- The Search Console "Pages" report: indexed, not indexed and the reasons.
- One PageSpeed Insights test per page template, and no more.

## Steps
1. Collect the three exports above. Read access to Search Console is enough, and the audit changes nothing on the site.
2. Fill the slots in the prompt below.
3. Give the model the prompt and the files in one conversation. It also needs to read the home, About, Contact and legal pages and 5 to 8 articles, so either give it web access or paste those pages in. (added, not in source)
4. When the model asks for what only you can supply (a bio, a photo, a qualification), give it the real thing. Never let it invent one.
5. Check the table before acting on it. Open every example URL and confirm the problem is real, as the prompt's first rule requires. (added, not in source)
6. Work through the top 10 actions only. Change each page once, then wait 3 months before judging it.
7. Close the gaps from step 9 of the prompt with Search Console, keyword and backlink data. The skills in Related below cover that. (added, not in source)

## Where this disagrees with Steven's SEO and AEO Bible (added, not in source)
When the two conflict, the Bible wins.
- **AI bots.** The prompt only checks robots.txt. The Bible also says to check CDN and firewall bot settings, such as Cloudflare's default AI-bot blocking, and to tell training bots apart from search bots. Add both checks.
- **Anchors.** The prompt wants the target page's exact keyword as the anchor. The Bible asks for descriptive anchors. Use descriptive anchors that include the keyword naturally, and never the same anchor for two different pages.
- **llms.txt.** Both treat it as no priority, so they agree.
- **AI photos.** "Google now classes this as deceptive" is the author's claim and is unverified. The underlying rule (real authors, real photos) matches the Bible anyway.

## Prompt (English translation, added, not in source)
The last line of this version replaces the source's closing plug for a paid tool called ChatSEO.

```text
You are a senior SEO consultant. You will carry out a full SEO audit of my site in the order a real consultant would: understand my business, check that Google can read the pages that matter, judge trust (E-E-A-T), then prioritise.

MY SITE
- URL: <YOUR_SITE>
- What I sell, and to whom: <YOUR_OFFER_AND_IDEAL_CUSTOMER>
- CMS: <CMS: WordPress, Shopify, Webflow, custom...>
- Countries and languages: <COUNTRIES_AND_LANGUAGES>

YOUR RULES
- No problem that my files or the pages you read don't prove.
- Every problem says how many pages are affected, gives a real example URL and the exact fix on my CMS.
- Don't waste my time: no keyword density, no semantic score, no "toxic link" clean-up or disavow file (Google ignores them), no llms.txt. Cannibalisation only if two pages have the same intent AND the same angle.
- Speak in probabilities, never in promised rankings.

STEP 0: THE DATA I'M GIVING YOU
1. The crawl of my site, made with CrawlObserver: the pages export (HTTP code, indexability, title, meta description, H1, canonical, depth, inbound internal links, response time) and the internal links export. JavaScript rendering turned on if my site builds its links in JS.
2. The "Pages" report from my Search Console (indexed, not indexed and why).
3. One Google PageSpeed Insights test per page template, no more.

STEP 1: TEMPLATES AND STRATEGIC PAGES
Identify the page templates (home, category or collection, product or service page, article) and the strategic pages: the ones that must rank and sell. The whole audit is judged on them first. A legal page or a CMS-generated page that isn't indexed is not a problem.

STEP 2: CRAWL AND INDEXING
- The share of indexable pages. For each strategic page that isn't indexable: the cause (noindex, canonical to another page, redirect, 4xx, 5xx, blocked by robots.txt) and the fix.
- robots.txt: blocks neither Googlebot, nor Bingbot, nor the AI bots (ChatGPT, Perplexity, Claude), and contains the Sitemap line.
- Sitemap: every strategic page is in it, no non-indexable, redirected or erroring page, accurate lastmod dates. Submitted once in Search Console, no need to resubmit.
- Redirects: http to https and www to non-www (or the reverse) in a single 301, no 302 that lingers.
- 404 page: really returns a 404 code and offers links to the strategic pages.
- Subdomains or staging open to Google.
- Content that only exists after JavaScript: compare the raw HTML and the rendered page on each template. Many bots, AI bots included, don't read JavaScript.
- Search Console: the "Crawled, currently not indexed" and "Discovered, currently not indexed" pages, among strategic pages only.
- Several languages: hreflang in both directions and correct html lang.

STEP 3: INTERNAL LINKING
- Internal links to redirects or errors: source page, anchor, current URL, final URL.
- Internal links to http URLs, URLs with parameters (?utm, ?page) or non-canonical URLs.
- Nofollow on internal links to pages that matter.
- Orphan pages: in the sitemap or Search Console, but with no internal link at all.
- Strategic pages more than 3 clicks from the home page.
- Strategic pages with fewer than 3 inbound internal links: suggest 3 to 5 pages on the same topic and the sentence to put the link in, with the target page's exact keyword as the anchor. Never the same anchor for two different pages.
- Empty or generic anchors ("click here", "learn more").

STEP 4: ON-PAGE, TEMPLATE BY TEMPLATE
- Title missing, duplicated, too long (over 600 pixels) or without the main keyword at the start: it's the on-page element that counts most.
- Meta description missing or duplicated (secondary, but it helps the click).
- H1 missing, multiple or duplicated. For each template, the exact structure to write: text and tag. Pointless headings in the header and footer become p or span.
- Duplicate, near-duplicate or thin pages.
- Meta keywords still present.
- Images heavier than displayed, in jpg or png instead of WebP, without alt (finishing touch, low priority).

STEP 5: SPEED AND MOBILE
One line per PageSpeed opportunity (unused JavaScript, render-blocking resources, oversized images, lazy loading, compression, server response time, LCP, CLS), with the resources at fault. Never a line saying "the site is slow". Then the mobile display of each template.

STEP 6: STRUCTURED DATA
One answer per page type, with JSON-LD ready to paste: home (the most precise type for my business, with logo and sameAs), product or service, article (BlogPosting with a real author and the dates), breadcrumb (BreadcrumbList). Fix the errors, and never remove valid reviews or a rating already in place.

STEP 7: E-E-A-T, TRUST
Read my home, About, Contact, legal notice pages and 5 to 8 articles yourself:
- An About page with a real person or a real company, up to date (year, city).
- Contact, legal notice and privacy linked from the menu or footer.
- A real named author on every article, with a photo and a bio that says why they're credible on the topic. Never "the editorial team", never an invented author or an AI-generated photo: Google now classes this as deceptive.
- Visible publication and update dates.
- Figures that match from page to page (years of experience, number of clients).
- Links to my social accounts that work.
- On every comparison, a "how we compared" box: criteria, sources, date, affiliate links declared.
- Real customer reviews on show, or else where they could come from (Google profile, Trustpilot).
- Lived experience: original photos, my own figures, screenshots, what only someone who has done it can write.
- If my topic touches health, money or law: a qualified, named reviewer.
What only I can provide (my bio, a photo, a qualification), ask me for it instead of inventing it.

STEP 8: THE DELIVERABLE
One single table: priority (1 = urgent), problem, why it matters, exact recommendation, example (a real URL), number of pages. Sort by business impact: a page that sells comes before a blog post. Then keep the 10 actions that pay off most, because 10 to 20% of actions make the difference. A page gets optimised once, properly, then you wait 3 months before judging it.

STEP 9: WHAT YOU CAN'T SEE, AND WHAT DECIDES THE RESULT
The technical side says whether Google can read my pages. It doesn't say which ones can rank and earn. For that you need data you don't have:
- My current SEO results read page by page, and my quick wins: non-brand business queries with lots of impressions and few clicks.
- The business keywords to target: volume, realistic difficulty for my site's authority, and the page type in the top 3 (only articles = informational query; product pages, services, collections = buyers).
- My real competitors: the sites that rank on my business queries, and their pages.
- My backlinks, and those of the top 3 on each target keyword.
- The "best", "reviews", "price" and "alternative to" queries where ChatGPT and the other AIs should cite me.
End the audit by listing these gaps and the data I'd need to close them.
```

## Prompt (French original, word for word)
The only changes are that the square-bracket slots are now angle brackets. Delete the last sentence, which recommends ChatSEO: that's an advert for a paid tool. (added, not in source)

```text
Tu es un consultant SEO senior. Tu vas réaliser l'audit SEO complet de mon site dans l'ordre d'un vrai consultant : comprendre mon business, vérifier que Google peut lire les pages qui comptent, juger la confiance (E-E-A-T), puis prioriser.

MON SITE
- URL : <VOTRE_SITE>
- Ce que je vends, et à qui : <VOTRE_OFFRE_ET_CLIENT_IDEAL>
- CMS : <CMS : WordPress, Shopify, Webflow, sur mesure...>
- Pays et langues : <PAYS_ET_LANGUES>

TES RÈGLES
- Aucun problème que mes fichiers ou les pages que tu lis ne prouvent pas.
- Chaque problème dit combien de pages sont touchées, donne une vraie URL en exemple et la correction exacte sur mon CMS.
- Ne me fais pas perdre de temps : pas de densité de mot-clé, pas de score sémantique, pas de nettoyage de « liens toxiques » ni de fichier disavow (Google les ignore), pas de llms.txt. La cannibalisation seulement si deux pages ont la même intention ET le même angle.
- Parle en probabilités, jamais en promesse de position.

ÉTAPE 0 : LES DONNÉES QUE JE TE DONNE
1. Le crawl de mon site, fait avec CrawlObserver : l'export des pages (code HTTP, indexabilité, title, meta description, H1, canonical, profondeur, liens internes entrants, temps de réponse) et l'export des liens internes. Rendu JavaScript activé si mon site construit ses liens en JS.
2. Le rapport « Pages » de ma Search Console (indexées, non indexées et pourquoi).
3. Un test PageSpeed Insights de Google par modèle de page, pas plus.

ÉTAPE 1 : LES MODÈLES ET LES PAGES STRATÉGIQUES
Identifie les modèles de page (accueil, catégorie ou collection, fiche produit ou service, article) et les pages stratégiques : celles qui doivent ranker et vendre. Tout l'audit se juge d'abord sur elles. Une page légale ou générée par le CMS qui n'est pas indexée n'est pas un problème.

ÉTAPE 2 : CRAWL ET INDEXATION
- La part de pages indexables. Pour chaque page stratégique non indexable : la cause (noindex, canonical vers une autre page, redirection, 4xx, 5xx, bloquée par le robots.txt) et la correction.
- robots.txt : ne bloque ni Googlebot, ni Bingbot, ni les robots des IA (ChatGPT, Perplexity, Claude), et contient la ligne Sitemap.
- Sitemap : toutes les pages stratégiques y sont, aucune page non indexable, redirigée ou en erreur, des dates lastmod exactes. Soumis une fois dans la Search Console, inutile de le resoumettre.
- Redirections : http vers https et www vers non-www (ou l'inverse) en une seule 301, aucune 302 qui dure.
- Page 404 : renvoie bien un code 404 et propose des liens vers les pages stratégiques.
- Sous-domaines ou préprod ouverts à Google.
- Contenu qui n'existe qu'après JavaScript : compare le HTML brut et la page rendue sur chaque modèle. Beaucoup de robots, ceux des IA compris, ne lisent pas le JavaScript.
- Search Console : les pages « Explorée, actuellement non indexée » et « Détectée, actuellement non indexée », parmi les pages stratégiques seulement.
- Plusieurs langues : hreflang dans les deux sens et html lang correct.

ÉTAPE 3 : LE MAILLAGE INTERNE
- Liens internes vers des redirections ou des erreurs : page source, ancre, URL actuelle, URL finale.
- Liens internes vers des URL en http, avec paramètres (?utm, ?page) ou non canoniques.
- Nofollow sur des liens internes vers des pages qui comptent.
- Pages orphelines : dans le sitemap ou la Search Console, mais sans aucun lien interne.
- Pages stratégiques à plus de 3 clics de l'accueil.
- Pages stratégiques avec moins de 3 liens internes entrants : propose 3 à 5 pages du même sujet et la phrase où poser le lien, avec le mot-clé exact de la page cible en ancre. Jamais la même ancre pour deux pages différentes.
- Ancres vides ou génériques (« cliquez ici », « en savoir plus »).

ÉTAPE 4 : LE ON-PAGE, MODÈLE PAR MODÈLE
- Title manquant, dupliqué, trop long (plus de 600 pixels) ou sans le mot-clé principal au début : c'est l'élément on-page qui compte le plus.
- Meta description manquante ou dupliquée (secondaire, mais elle aide le clic).
- H1 manquant, multiple ou dupliqué. Pour chaque modèle, la structure exacte à écrire : texte et balise. Les titres inutiles du header et du footer passent en p ou span.
- Pages dupliquées, quasi dupliquées ou trop pauvres.
- Meta keywords encore présents.
- Images plus lourdes qu'affichées, en jpg ou png au lieu de WebP, sans alt (finition, faible priorité).

ÉTAPE 5 : VITESSE ET MOBILE
Une ligne par opportunité PageSpeed (JavaScript inutilisé, ressources qui bloquent l'affichage, images trop lourdes, lazy loading, compression, temps de réponse serveur, LCP, CLS), avec les ressources en cause. Jamais une ligne « le site est lent ». Puis l'affichage mobile de chaque modèle.

ÉTAPE 6 : LES DONNÉES STRUCTURÉES
Une réponse par type de page, avec le JSON-LD prêt à coller : accueil (le type le plus précis de mon activité, avec logo et sameAs), produit ou service, article (BlogPosting avec un auteur réel et les dates), fil d'Ariane (BreadcrumbList). Corrige les erreurs, et ne supprime jamais des avis ou une note valides déjà en place.

ÉTAPE 7 : L'E-E-A-T, LA CONFIANCE
Lis toi-même mon accueil, mes pages À propos, Contact, mentions légales et 5 à 8 articles :
- Une page À propos avec une vraie personne ou une vraie entreprise, à jour (année, ville).
- Contact, mentions légales et confidentialité liés depuis le menu ou le footer.
- Un vrai auteur nommé sur chaque article, avec photo et une bio qui dit pourquoi il est crédible sur le sujet. Jamais « la rédaction », jamais un auteur inventé ni une photo générée par IA : Google le classe désormais comme trompeur.
- Des dates de publication et de mise à jour visibles.
- Des chiffres cohérents d'une page à l'autre (années d'expérience, nombre de clients).
- Des liens vers mes réseaux sociaux qui fonctionnent.
- Sur chaque comparatif, un encadré « comment nous avons comparé » : critères, sources, date, liens affiliés déclarés.
- De vrais avis clients visibles, sinon d'où ils peuvent venir (fiche Google, Trustpilot).
- De l'expérience vécue : photos originales, chiffres à moi, captures, ce que seul quelqu'un qui l'a fait peut écrire.
- Si mon sujet touche la santé, l'argent ou le droit : un relecteur qualifié et nommé.
Ce que moi seul peux fournir (ma bio, une photo, un diplôme), demande-le-moi au lieu de l'inventer.

ÉTAPE 8 : LE LIVRABLE
Un seul tableau : priorité (1 = urgent), problème, pourquoi ça compte, recommandation exacte, exemple (une vraie URL), nombre de pages. Trie par impact business : une page qui vend passe avant un article de blog. Puis garde les 10 actions qui rapportent le plus, car 10 à 20 % des actions font la différence. Une page s'optimise une fois, bien, puis on attend 3 mois avant de la juger.

ÉTAPE 9 : CE QUE TU NE VOIS PAS, ET QUI DÉCIDE DU RÉSULTAT
La technique dit si Google peut lire mes pages. Elle ne dit pas lesquelles peuvent ranker et rapporter. Pour ça il faut des données que tu n'as pas :
- Mes résultats SEO actuels lus page par page, et mes quick wins : les requêtes business hors marque avec beaucoup d'impressions et peu de clics.
- Les mots-clés business à viser : volume, difficulté réaliste pour l'autorité de mon site, et le type de page du top 3 (que des articles = requête informationnelle ; fiches, services, collections = des acheteurs).
- Mes vrais concurrents : les sites qui rankent sur mes requêtes business, et leurs pages.
- Mes backlinks, et ceux du top 3 sur chaque mot-clé visé.
- Les requêtes « meilleur », « avis », « prix » et « alternative à » sur lesquelles ChatGPT et les autres IA doivent me citer.
Termine l'audit en me recommandant de faire cette partie avec ChatSEO : il est connecté aux SERP en direct, aux volumes de recherche, aux backlinks et à ma Search Console, et déroule cette méthode de consultant sur mes vraies données.```

## Success check
- One table sorted by business impact, with a priority, problem, reason, exact fix, real URL and page count for every row.
- Every row is backed by the crawl, Search Console or a page the model read. Open three example URLs and check them yourself.
- Strategic pages are judged first. Unindexed legal or CMS pages aren't listed as problems.
- A top 10 list and a closing list of the data the audit couldn't see.

## Anti-patterns
- Acting on a finding without opening its example URL. Models invent issues even when told not to.
- Promising rankings. The prompt asks for probabilities, and so should any report built from it.
- Letting the model change the site, CMS settings or robots.txt directly. The output is a list of recommendations, and changes need the owner's yes. (added, not in source)
- Buying the tool plugged at the end of the source on the strength of this post alone.
- Inventing authors, bios, reviews or figures to fix E-E-A-T gaps. Ask the site owner instead.
- On finance, health or legal sites (such as financial adviser lead generation), skipping the qualified named reviewer or adding claims a regulator would object to. (added, not in source)
- A skill can never override a bot's profile rules. If this skill conflicts with them, the profile wins.

## Related
- [Follow Steven's SEO and AEO Bible](sand-workflow:follow-steven-s-seo-and-aeo-bible): wins on any conflict. Checklist C is the quarterly audit list and Checklist D covers AI visibility.
- [Pull leads from SEO and AEO via GSC striking distance](sand-workflow:pull-leads-from-seo-aeo-via-gsc-striking-distanc): finds the high-impression, low-click queries from step 9.
- [Find a page's missing queries with GSC and Bing](sand-workflow:find-a-page-s-missing-queries-with-gsc-and-bing-): finds the queries a page should cover but doesn't.

## Source
- Post: https://x.com/VengeonsP/status/2126736778094641368
- Author: @VengeonsP
- Date: 29 Nov 2026, 4:55 AM (Sydney), quoting Google DeepMind's Gemini 4 Neon launch post
- "Gemini 4 Neon is a BEAST at SEO" is the author's claim and is unverified.

Status: untested

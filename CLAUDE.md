# Consignes pour Claude — CV de Med Karim Bchini

## Ce dépôt est la référence

**`karimtn/cv` est la seule version de référence du CV.** Pour toute question sur le CV de Karim (comparer à une offre, adapter, corriger), partir d'ici : `index.html` (données de tous les profils) et `pdf/`. Les CV Markdown du dépôt `karimtn/linkedin-cv` sont des archives plus anciennes : ne pas s'en servir comme source.

Site en ligne : https://karimtn.github.io/cv/ (ex. `#fr-ia`, `#en-staff`).

## Faits à respecter

- Java : API REST Spring Boot + JPA (front Angular et app mobile), Jenkins, SonarQube, chez **French Co** (2018–2020), confirmé par Karim. Visible uniquement dans le profil caché `java` (titre French Co surchargé via `tv`). Pas chez Proxym IT.

- **Autorisation de travail** : éligible à la **carte bleue européenne (Passeport Talent)**, sans opposabilité de la situation de l'emploi. **Pas** « salarié qualifié » : Karim n'a pas de diplôme français. Seuil de salaire carte bleue 2026 : 59 373 € brut/an (à revérifier à chaque nouvelle année).
  **Ne plus l'afficher sur le CV** (décision de Karim, 9 déc. 2026) : la ligne a été retirée du bloc Contact de tous les profils. Le sujet est abordé dans le premier message ou le premier appel. Les données `permitv` restent dans `index.html` pour pouvoir la rétablir.
- Diplôme : ingénieur ESPRIT (Tunis, 2007–2010). Localisation affichée : Paris (relocalisation en cours).
- MongoDB : utilisé chez Les Argonautes (avec Node.js).
- Cloud : AWS, Azure, et **GCP (utilisé chez NEXT)**.
- Confirmé par Karim (17 déc. 2026) : **PostgreSQL** utilisé chez autobiz ; **SonarQube** chez French Co pour l'audit de code (avec Jenkins) ; **NestJS** uniquement sur un projet personnel (toujours le préciser) ; chez French Co, développement d'une **plateforme de mise en conformité RGPD** (pas d'autre détail connu). Implication RGPD chez autobiz : trop vague, ne pas l'écrire.
- Projet agent : `karimtn/jeff-browser` (public). L'agent n'a pas encore tourné sur de vrais sites avec Playwright : ne pas l'affirmer.

## Profil Architecte Solution (`archi`)

Profil caché pour les postes d'Architecte Solution en ESN / conseil (`#fr-archi`, `#en-archi`), 2 pages. Faits confirmés par Karim (9 déc. 2026) :
- **NEXT** (mêmes dates que le reste du CV : juin 2020 – févr. 2022) : contribution à des réponses à appels d'offres, dont **celui des solutions digitales des JO Paris 2024** (proposition technique, architecture cible, socle technique de référence pour une solution en marque blanche) ; cadrage et choix structurants ; architecture initiale d'une plateforme produit. **JO Paris 2024 = une réponse à appel d'offres, pas un programme livré.** Ne jamais mentionner l'issue commerciale des AO. NEXT est une société, pas une plateforme.
- **French Co** : bras droit du chef de projet (en plus du poste de développeur front-end). JO Paris 2024 n'a rien à voir avec French Co.
- **Secteur public** : un ministère (pays, employeur et période pas encore précisés : ne pas les inventer).
- Compétences confirmées pour ce profil : C4, ADR, migration et réversibilité, chiffrage, soutenance, OWASP, RGPD, property-based testing.
- Révision du 11 déc. 2026 (cible : ESN type Capgemini) : bloc autobiz ouvert par les puces d'architecture (marque blanche, event-driven, facture Lambda) via des puces `archi` dédiées et `-archi` sur les versions génériques ; ligne de compétences `archia` (Architecture IA) ajoutée ; ligne `qualarch` retirée de ce profil pour tenir sur 2 pages ; fin du résumé orientée gouvernance (C4, ADR, sécurité, réversibilité, coûts). Pas de certification cloud à ce jour : ne pas en ajouter avant que Karim l'ait obtenue.
- Version ATS du profil (`?print&ats#fr-archi`) : `pdf/archi-fr-ats.pdf` et `pdf/archi-en-ats.pdf` (2 pages), à régénérer avec les PDF classiques après chaque modification du profil.

## Versions ATS

Une colonne, texte lisible par les filtres automatiques (`?print&ats#<lang>-<profil>`). Existent pour : `lead`, `ey`, `archi`, `ia`, `tn` (`pdf/<profil>-<lang>-ats.pdf`, 2 pages pour `archi` et `ia`). Les régénérer en même temps que les PDF classiques du profil.

## Profil Allemagne (`de`)

Profil caché pour le marché allemand, construit sur le profil Staff : lieu « Tunis · relocalisation en Allemagne », **Blue Card allemande** (spécialiste IT, seuil réduit 2026 : 45 934,20 € brut/an, à revérifier chaque année), anglais comme langue de travail. Son lieu, son autorisation et ses langues viennent de `locv`, `permitv` et `langsv`, ses projets de `pj` et ses compétences IA de `SK.aide`. Le niveau d'allemand n'est pas encore indiqué.

## Profil Team Lead (`tle`)

Fait pour l'offre arculus (Jungheinrich), Team Lead Engineering à Munich : management d'équipe, pas de décisions techniques. L'offre demande 2 ans de management hiérarchique (entretiens individuels, évaluations, rémunération, recrutement). Le CV n'affirme que ce qui est connu : 4 développeurs encadrés et accompagnés chez NEXT (1 an 9 mois), CI/CD et Docker introduits, workflow IA chez autobiz. Confirmé par Karim (9 déc. 2026) pour NEXT : 1:1 réguliers avec les 4 développeurs, entretiens de recrutement, encadrement de freelances externes (répartition du travail, revue de code, standards). **Non confirmé, ne pas ajouter** : évaluations de performance, rémunération/salaires, onboarding.

## Profil EY (`ey`)

Profil caché pour l'offre EY « Tech Lead Digital Engineering » (Paris La Défense, déc. 2026) : combine le lead (NEXT, `tle`), l'avant-vente (`archi`) et l'IA dans le développement (`fde`). Confirmé par Karim (10 déc. 2026) : corrections d'accessibilité chez autobiz en appliquant le RGAA ; certificat « Green Digital Certificate Program » (INCO Academy et LinkedIn, 27 sept. 2025 : fondamentaux, principes d'écoconception, coûts environnementaux de l'IA, projet final) ; observabilité avec OpenTelemetry et CloudWatch. Pas encore confirmés : DDD, monorepos, AI Act. Révision du 17 déc. 2026 (offre Tech Lead Fullstack IA, SCRIBE I.S.) : groupes de compétences `eyback` (avec NestJS projet personnel et PostgreSQL) et `eyqual` (SonarQube, OWASP, RGPD, CI/CD, Jenkins) à la place de `back`, `qualarch` et `secu` ; puces French Co SonarQube/Jenkins et plateforme RGPD visibles dans ce profil. PDF classique : 3 pages ; version ATS : 2 pages. Résumé : ne pas présenter Karim comme Tech Lead actuel ; lead chez NEXT (2020 – 2022), ingénieur senior sans le titre chez autobiz, avec sa phrase « même en étant full-stack, je réfléchis toujours en tant que lead » (souhaitée par Karim, 10 déc. 2026).

## Profil Tunis (`tn`)

Profil caché pour les postes basés à Tunis, que Karim vise **pour le moment** en attendant la France (décision du 17 déc. 2026). Construit sur le profil Front-end (`inc:['front']`, mêmes compétences), titre « Développeur Front-End React / Next.js Senior », lieu « Tunis, Tunisie » via `locv`, usage quotidien de l'IA (Claude, MCP) dans le résumé. Fait pour l'annonce de recrutement au Lac 2 (React/Next.js, IA au quotidien, SSR et performance web ; contacts Khaoula Fouzaï et Karima Sassi). SSR non confirmé : ne pas l'affirmer. PDF : `tn-fr.pdf` (3 pages), `tn-fr-ats.pdf` (2 pages), et versions EN.

## Modifier le CV

1. Les données sont dans `index.html` : `V` (profils), `SK` (compétences, communes à tous les profils), `J` (expériences), `P` (projets), `E` (formation). Les tags (`'ia back'`, `'-ia'` pour exclure un profil) décident où chaque élément s'affiche. Dans `E`, un 3e élément facultatif porte les tags (le certificat Green Digital est exclu de staff, de, fde, swe et archi pour garder leur nombre de pages).
2. Régénérer les PDF (28 fichiers) avec Chrome sans tête :
   ```bash
   for r in lead staff ia fde swe tljs lnode aipe java de tle archi fullstack back front; do for l in fr en; do
     google-chrome --headless=new --no-sandbox --disable-gpu --no-pdf-header-footer \
       --virtual-time-budget=3000 --print-to-pdf=pdf/$r-$l.pdf "file://$PWD/index.html?print#$l-$r"
   done; done
   ```
   Les profils IA, FDE, SWE, TLJS, LNODE, AIPE, JAVA, DE, TLE et ARCHI doivent tenir sur **2 pages** ; vérifier le rendu.
   Les profils `fde` (Forward Deployed Engineer) et `swe` (Senior Software Engineer, fait pour l'offre Sanofi) ainsi que `tljs` (Tech Lead Full-Stack JS/TS, fait pour l'offre lemlist) et `lnode` (Lead Full-Stack Engineer Node.js, fait pour l'offre 1GLOBAL Berlin/Lisbonne ; lieu et autorisation propres via `locv`/`permitv`) ainsi que `aipe` (AI Product Engineer, fait pour l'offre d'Édouard Ladroit : marketplace travel, agents LLM, evals) et `java` (Lead Full-Stack Java / Angular, fait pour les offres Java/Angular de Lyon) et `de` (marché allemand) et `tle` (Engineering Team Lead, fait pour l'offre arculus à Munich ; mêmes lieu, autorisation et langues que `de`) sont cachés : pas dans `ORDER`, accessibles par leur adresse (`#fr-fde`, `#en-swe`…). Un profil avec `inc` affiche les éléments dont un tag figure dans `inc`.
3. Pousser `main`, puis `main:gh-pages` (le site est publié depuis `gh-pages`).

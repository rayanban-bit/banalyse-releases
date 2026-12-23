# Politique de confidentialité de Banalyse · Banalyse privacy policy

[Français](#politique-de-confidentialité) · [English](#privacy-policy)

---

## Politique de confidentialité

*En vigueur le 23 décembre 2026. Les versions précédentes sont dans l'historique de ce fichier.*

### En bref

Banalyse ne vous demande rien sur vous : pas de compte, pas de nom, pas d'adresse e-mail. Il n'envoie jamais vos fichiers ni vos mesures : les calculs se font sur votre appareil. Il ne fait pas de publicité.

Le site web compte les pages vues avec l'outil de son hébergeur, Vercel, sans cookie. Vous pouvez refuser ce comptage dans les réglages du site.

Le site propose aussi une mesure d'audience plus détaillée, avec PostHog, **seulement si vous l'acceptez**. Un bandeau vous pose la question, et refuser est aussi simple qu'accepter.

L'application Windows ne compte rien.

Les données personnelles en jeu sont techniques : l'adresse IP de votre appareil, que voient l'hébergeur du site et GitHub, et les informations de visite décrites plus bas. Si vous nous écrivez, nous recevons aussi votre message.

### Qui est responsable

Banalyse est publié par un développeur indépendant, sous le nom « Banalyse ». Dans cette politique, « Banalyse » et « nous » désignent ce développeur. C'est lui qui est responsable des traitements de données décrits ici.

Contact pour toute question sur vos données : **contact@banalyse.app**

### Quelles règles nous suivons

- Nous suivons le règlement général sur la protection des données (RGPD).
- Pour les cookies et autres traceurs, nous suivons les règles européennes (directive « vie privée et communications électroniques »), en prenant pour référence les recommandations de la CNIL.
- Si la loi de votre pays vous donne d'autres droits, vous les gardez.

### Vos projets

Un projet enregistré est un fichier `.banalyse`, à l'emplacement que vous choisissez. Ce que vous saisissez ou filmez dans un projet reste dans vos fichiers, sur votre appareil. Nous n'y avons pas accès.

### La version web

La version web (https://www.banalyse.app, aussi accessible à https://banalyse.vercel.app) a besoin d'internet pour s'ouvrir. Ensuite, tous les calculs se font dans votre navigateur.

Elle garde dans votre navigateur, sur votre appareil seulement :
- la liste des projets récents (jusqu'à 8, avec une copie de chacun pour pouvoir le rouvrir) ;
- les copies de secours du travail non enregistré ;
- votre langue, votre thème et la taille des panneaux ;
- votre choix « Ne pas compter mes visites », si vous l'avez activé ;
- votre réponse à la question « Mesure d'audience détaillée », avec sa date ;
- si vous l'avez acceptée, l'identifiant et l'état de PostHog (voir plus bas) ;
- le temps de passer d'un outil à l'autre, une copie du projet transmis.

Banalyse n'envoie aucune de ces données, sauf ce que PostHog transmet si vous l'avez accepté (voir plus bas). Vous pouvez tout effacer en supprimant les données de ce site dans votre navigateur. Vos choix sont alors effacés eux aussi, et le bandeau vous reposera la question.

### Mesure d'audience du site web (Vercel)

Le site web compte ses visites, sur toutes ses pages, avec l'outil de son hébergeur, **Vercel Web Analytics**. Nous voulons savoir combien de pages sont vues, et d'où viennent les visites, pour savoir si Banalyse est utilisé et améliorer le site.

**Ce qui est compté.**
- Les pages vues et le nombre de visiteurs.
- Selon Vercel, peuvent être enregistrés avec chaque page vue :
  - l'heure ;
  - l'adresse de la page ;
  - le site d'où vous venez ;
  - le pays, la région et la ville approximatifs, déduits de la connexion ;
  - le système, le navigateur et le type d'appareil (ordinateur, tablette, téléphone).

**Ce qui n'est pas compté.**
- Aucun clic, aucune saisie.
- Vos fichiers, vos mesures et vos projets ne sont jamais envoyés.
- L'application Windows (installateur du site, MSI, Microsoft Store) ne charge pas cet outil : elle ne compte rien.

**Comment Vercel compte.** Selon Vercel :
- Web Analytics n'utilise pas de cookies ;
- il reconnaît un visiteur grâce à une empreinte calculée à partir de la requête, remise à zéro chaque jour : on ne peut donc pas suivre un visiteur d'un jour à l'autre, ni d'un site à l'autre ;
- les données ne sont liées ni à une personne ni à une adresse IP, et servent seulement à des statistiques globales.

Ce sont les descriptions de Vercel : https://vercel.com/docs/analytics/privacy-policy. Le script et les comptages passent par l'adresse du site lui-même (`/_vercel/insights/`), et Vercel les reçoit.

**Comment refuser.**
- Dans les réglages du site, rubrique « Données et confidentialité », activez « Ne pas compter mes visites ». Ce choix est désactivé au départ et gardé dans ce navigateur, sur cet appareil. Tant qu'il est activé, le site ne charge pas l'outil de Vercel, et PostHog n'est ni proposé ni chargé.
- Si votre navigateur envoie le signal « Do Not Track » (« Ne pas me pister ») ou « Global Privacy Control », vos visites ne sont pas comptées non plus.
- L'application Windows, elle, ne compte jamais rien.

### Mesure d'audience détaillée (PostHog), avec votre accord

Sur le site web seulement, Banalyse peut aussi utiliser **PostHog**, un outil de mesure d'audience plus détaillé. Il nous aide à comprendre comment le site est utilisé, pour l'améliorer. **Il ne fonctionne que si vous l'acceptez.**

**On vous demande d'abord.**
- Tant que vous n'avez pas répondu, un bandeau « Mesure d'audience détaillée » vous propose « Accepter » ou « Refuser », avec un lien vers cette politique. Les deux boutons ont le même poids.
- Tant que vous n'avez pas accepté, le code de PostHog n'est pas chargé et rien ne lui est envoyé.
- Vous pouvez utiliser le site sans répondre. Le bandeau reste alors affiché sur chaque page.
- Votre réponse est gardée dans ce navigateur pendant 6 mois. Ensuite, le bandeau vous repose la question. Tant que vous n'avez pas accepté de nouveau, PostHog n'est pas chargé, et son identifiant est effacé de ce navigateur.

**Quand on ne vous demande rien.** PostHog n'est jamais proposé ni chargé :
- dans l'application Windows ;
- si votre navigateur envoie « Do Not Track » ou « Global Privacy Control » ;
- si vous avez activé « Ne pas compter mes visites ».

**Ce que PostHog reçoit, si vous acceptez.**
- Les pages que vous ouvrez sur le site : leur adresse et la page d'où vous venez. Quand vous quittez une page : combien de temps vous y êtes resté et jusqu'où vous l'avez fait défiler.
- Les clics sur les liens et les boutons, et seulement eux. PostHog sait qu'on a cliqué sur un lien ou un bouton, et où il se trouve dans la page, mais pas ce qui est écrit dessus, ni où mène le lien, ni ses autres attributs. Certains boutons portent le nom de vos projets ou de vos données : ce nom n'est pas envoyé.
- Des informations sur votre navigateur : son nom et sa version, le système, le type d'appareil, la taille de l'écran et de la fenêtre, la langue du navigateur et le fuseau horaire.
- Si le lien qui vous a amené en contient, ses paramètres de campagne (par exemple `utm_source`).
- Un identifiant tiré au hasard, gardé dans le stockage local de ce navigateur (pas dans un cookie), pour reconnaître un visiteur qui revient avec le même navigateur. Et un identifiant de visite, pour regrouper les pages vues d'une même visite. Pour l'onglet ouvert, PostHog garde aussi quelques informations dans le stockage de session du navigateur.

**Ce que PostHog ne reçoit pas.**
- Rien de ce que vous saisissez, aucun de vos fichiers, aucune de vos mesures.
- Pas d'enregistrement de vos sessions, pas de carte des clics, pas de sondage, pas d'expérience, pas de capture d'erreurs ni de performances.
- Pas de fiche de personne : PostHog ne relie vos visites ni à un nom, ni à une adresse e-mail, ni à un compte. Il relie seulement entre elles les visites faites avec le même navigateur, grâce à l'identifiant tiré au hasard.
- Le code de PostHog fait partie du site : aucun script n'est téléchargé depuis PostHog.

**Où vont les données.**
- Les données vont vers les serveurs de PostHog dans l'Union européenne (`https://eu.i.posthog.com`). Selon PostHog, ce service est hébergé à Francfort.
- PostHog reçoit l'adresse IP de votre appareil avec chaque envoi. Nous avons réglé PostHog pour qu'il ne l'enregistre pas avec les données. Selon PostHog, elle peut servir au passage, juste avant d'être écartée, à reconnaître les robots.
- PostHog Inc. est une société des États-Unis. Selon PostHog, son personnel et certains de ses sous-traitants peuvent accéder aux données depuis l'extérieur de l'Union européenne, par exemple pour l'assistance. Ces accès reposent alors, selon l'accord de traitement des données de PostHog, sur le cadre de protection des données UE–États-Unis, auquel PostHog Inc. participe (RGPD, art. 45), et sur les clauses contractuelles types de la Commission européenne (RGPD, art. 46).

**Changer d'avis.**
- À tout moment, choisissez « Accepter » ou « Refuser » :
  - en bas de la page d'accueil, de la page d'installation et de la page des fichiers de test, avec le lien « Mesure d'audience détaillée » ;
  - dans les outils, avec les réglages (roue dentée), rubrique « Données et confidentialité », ligne « Mesure d'audience détaillée (PostHog) ».
- Refuser arrête PostHog tout de suite et efface de ce navigateur ce que PostHog y gardait (ses clés `ph_`).
- Activer « Ne pas compter mes visites » arrête aussi PostHog et efface ces clés.
- Retirer votre accord ne remet pas en cause ce qui a été envoyé avant. Ces données ne portent ni votre nom ni votre adresse e-mail. Une fois l'identifiant effacé, nous ne pouvons plus les retrouver. Elles sont effacées au bout de la durée indiquée dans « Pourquoi, sur quelle base, et combien de temps ».

### L'application Windows

L'application Windows fonctionne sans connexion. Elle garde sur votre ordinateur, dans son dossier de données (`%LOCALAPPDATA%\com.banalyse.desktop`) :
- la liste des projets récents : pour chacun, l'emplacement du fichier, son nom, son titre, l'outil, la date d'ouverture et, s'il y en a une, le nom de la vidéo ;
- l'état de ces fichiers, pour remarquer un changement fait en dehors de Banalyse ;
- les copies de secours du travail non enregistré ;
- vos réglages ;
- les données du composant d'affichage de Windows (WebView2).

Pour la copie du Microsoft Store, Windows range ce dossier dans le dossier propre à l'application.

Banalyse n'envoie aucune de ces données. D'autres logiciels peuvent copier ce dossier selon leurs propres réglages, par exemple la sauvegarde de Windows ou les outils de votre établissement.

Pour effacer ces données :
- **copie du Microsoft Store** : la désinstaller supprime ce dossier ;
- **copie installée depuis le site** : cochez « Supprimer les données de l'application » en la désinstallant, ou supprimez le dossier vous-même ;
- **copie installée par un établissement (MSI)** : supprimez le dossier, ou demandez-le à l'administrateur de l'ordinateur.

Vos projets restent où vous les avez enregistrés.

### Le téléchargement

La page d'installation du site (`/installer/`) ne fait que donner des liens. Ces liens mènent vers GitHub (`github.com/rayanban-bit/banalyse-releases`), et vers le Microsoft Store quand Banalyse y est proposé. Rien n'est demandé à ces services avant que vous cliquiez. Le téléchargement se fait chez eux, sous leurs propres règles (voir « Qui reçoit quoi »). Comme les autres pages du site, la page d'installation est comptée par Vercel, sauf si vous l'avez refusé, et par PostHog, si vous l'avez accepté.

### Les mises à jour

- **Copie du Microsoft Store** : elle est mise à jour par le Store. Banalyse lui-même ne vérifie jamais les mises à jour et ne contacte aucun serveur.
- **Copie installée depuis le site** :
  - elle vérifie au plus une fois par jour s'il existe une nouvelle version, en lisant un fichier public sur GitHub ;
  - cette demande ne contient aucune donnée vous concernant, mais GitHub voit l'adresse IP de l'ordinateur, comme pour toute visite d'un site ;
  - vous pouvez désactiver cette vérification dans les réglages (À propos) ;
  - si vous acceptez une mise à jour, elle est téléchargée depuis GitHub, et n'est installée que si sa signature est celle de Banalyse.
- **Version pour les établissements (MSI)** : elle ne vérifie rien. Ceux qui gèrent les ordinateurs la mettent à jour.
- **Bouton « Site web »** : dans les réglages de l'application, il ouvre le site de Banalyse dans votre navigateur. C'est alors une visite du site, décrite ci-dessus.

### Cookies

- Le site de Banalyse ne dépose pas de cookies.
- Selon Vercel, son outil de mesure d'audience n'en utilise pas non plus.
- PostHog est réglé pour garder son identifiant dans le stockage local du navigateur, pas dans un cookie.

Les règles européennes sur les traceurs s'appliquent aussi à ce stockage local. C'est pourquoi PostHog n'est chargé qu'avec votre accord. Le reste du stockage décrit dans « La version web » sert seulement au service que vous utilisez et à garder vos choix. Personne ne le lit à distance.

### Qui reçoit quoi

- **Vercel Inc.** (États-Unis) héberge le site pour notre compte.
  - Pour vous envoyer les pages, Vercel reçoit l'adresse IP de votre appareil, la page demandée et des informations techniques (navigateur, heure). Vercel peut garder ces informations dans ses journaux (« logs »), selon ses propres règles.
  - Pour la mesure d'audience, sauf si vous l'avez refusée, Vercel reçoit aussi les informations de visite décrites dans « Mesure d'audience du site web (Vercel) », et nous en montre des statistiques globales.

  Nous utilisons tout cela seulement pour faire fonctionner, protéger et améliorer le site. La politique de Vercel : https://vercel.com/legal/privacy-policy.
- **PostHog Inc.** (États-Unis), notre sous-traitant, seulement si vous avez accepté la mesure d'audience détaillée. Il reçoit pour notre compte les informations décrites dans « Mesure d'audience détaillée (PostHog), avec votre accord », sur ses serveurs de l'Union européenne, et nous en montre des statistiques. Pour l'accès depuis l'extérieur de l'Union européenne, voir « Où vont les données ». La politique de PostHog : https://posthog.com/privacy.
- **GitHub Inc.** (États-Unis) reçoit l'adresse IP de votre appareil :
  - lors de la vérification des mises à jour ;
  - quand vous téléchargez l'application ou une mise à jour.

  GitHub agit sous sa propre politique : https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement.
- **Microsoft** :
  - distribue la copie du Microsoft Store ;
  - fournit le composant d'affichage de Windows (WebView2). S'il manque sur l'ordinateur, l'installateur du site peut le télécharger depuis Microsoft.

  Selon vos réglages de Windows, Microsoft peut recevoir des données de diagnostic. Pour la copie du Store, Microsoft peut fournir à l'éditeur des statistiques globales (par exemple le nombre d'installations ou de plantages). Tout cela relève de la politique de Microsoft : https://privacy.microsoft.com.
- **Notre fournisseur de messagerie électronique** : si vous nous écrivez, votre message passe par lui.

Nous ne transmettons vos données à personne d'autre. Nous n'en vendons aucune.

### Pourquoi, sur quelle base, et combien de temps

| Données | Pourquoi | Base | Combien de temps |
|---|---|---|---|
| Adresse IP et informations techniques reçues par Vercel | Vous envoyer les pages, protéger le site | Intérêt légitime (RGPD, art. 6.1.f) | Selon les règles de conservation de Vercel |
| Informations de visite reçues par Vercel Web Analytics (site web seulement, sauf refus) | Savoir combien de pages sont vues et d'où viennent les visites, pour améliorer le site | Intérêt légitime (RGPD, art. 6.1.f) | Selon Vercel, l'empreinte de visite est remise à zéro chaque jour. Les statistiques sont gardées selon les règles de Vercel. |
| Informations envoyées à PostHog, décrites plus haut, et adresse IP reçue avec chaque envoi (site web seulement, avec votre accord) | Comprendre comment le site est utilisé et reconnaître les visiteurs qui reviennent, pour l'améliorer | Votre consentement (RGPD, art. 6.1.a ; directive « vie privée et communications électroniques », art. 5.3) | Dans votre navigateur : jusqu'à ce que vous refusiez, que votre accord ait plus de 6 mois, ou que vous effaciez les données du site. Chez PostHog : 12 mois après chaque envoi. Selon PostHog, l'effacement se fait ensuite par lots, dans les deux mois environ. L'adresse IP n'est pas enregistrée. |
| Adresse IP reçue par GitHub | Vérifier et télécharger des mises à jour signées | Intérêt légitime (RGPD, art. 6.1.f) | Selon la politique de GitHub |
| Vos messages | Vous répondre et traiter votre demande | Intérêt légitime (RGPD, art. 6.1.f) ; obligation légale pour une demande sur vos droits | Le temps de traiter votre demande ; ensuite, nous les effaçons |
| Données gardées sur votre appareil | Faire fonctionner Banalyse pour vous | Elles restent chez vous : nous ne les recevons pas | Jusqu'à ce que vous les effaciez |

Ces adresses IP et ces informations de visite servent uniquement à faire fonctionner, protéger, mettre à jour Banalyse, et à mesurer l'usage du site pour l'améliorer. Elles ne servent jamais à vous contacter, à établir un profil de personne, ni à de la publicité. Pour cela :
- nous n'utilisons aucun outil de publicité ;
- nous n'avons pas d'autre mesure d'audience que les deux décrites plus haut ;
- nous ne relions ces données à aucune autre ;
- les pages de Banalyse n'échangent de données en arrière-plan qu'avec leur propre adresse (servie par l'hébergeur, Vercel) et, seulement si vous l'avez accepté, avec les serveurs européens de PostHog.

Vous n'êtes obligé de nous fournir aucune donnée. Refuser PostHog ne change rien à ce que le site vous permet de faire. Aucune décision n'est prise automatiquement à votre sujet.

### Élèves, écoles et laboratoires

Banalyse est fait pour l'enseignement et la recherche : au collège, au lycée, dans le supérieur et en laboratoire. Des enfants de moins de 13 ans l'utilisent donc. Cette partie s'adresse à eux, à leurs parents et à leurs enseignants.

> **Si tu es élève.** Banalyse ne te demande ni ton nom, ni ton âge, ni ton adresse e-mail. Tu n'as pas besoin de compte. Tes mesures et tes vidéos restent dans tes fichiers : nous ne les voyons pas. Le site compte combien de pages sont vues, mais il ne te demande pas qui tu es.
>
> Un bandeau « Mesure d'audience détaillée » peut te demander si tu acceptes. Si tu as moins de 16 ans, clique sur « Refuser » : le site fonctionne exactement de la même façon.
>
> Si tu ne veux pas du tout être compté, ouvre les réglages du site, va dans « Données et confidentialité » et active « Ne pas compter mes visites ».
>
> Si tu as une question, demande à ton enseignant ou à un parent. N'écris pas d'informations sur toi sur un site public, comme GitHub.

**Ce que Banalyse ne fait pas :**
- pas de compte ;
- pas de publicité ;
- pas de mesure d'audience dans l'application Windows ;
- sur le site, seulement le comptage des pages vues de Vercel, que l'on peut refuser, et la mesure détaillée de PostHog, seulement si l'on accepte ;
- pas de fiche de personne ; si l'on accepte PostHog, il relie seulement les visites faites avec le même navigateur ;
- pas d'échange entre utilisateurs ;
- pas de localisation précise : seulement le pays, la région et la ville approximatifs que Vercel déduit pour ses statistiques.

Il ne demande aucune information personnelle aux élèves. Les données personnelles en jeu sont l'adresse IP de l'appareil, les informations de visite du site et, seulement après « Accepter », ce que reçoit PostHog, comme décrit plus haut.

**Le bandeau et les enfants.**
- Tous les visiteurs du site voient le bandeau de PostHog, y compris des élèves.
- Le bandeau demande aux moins de 16 ans de refuser. Nous ne vérifions pas l'âge : il faudrait pour cela recueillir davantage de données sur les enfants.
- Si cela devait changer, cette politique le dirait avant.

**Pour les établissements :**
- Un établissement peut utiliser Banalyse sans nous confier de données personnelles d'élèves.
- Ce que les élèves saisissent ou filment reste dans leurs fichiers, sur les appareils de l'établissement ou de la famille. Nous n'y avons pas accès.
- Pour que ni Vercel ni PostHog ne comptent les visites, et que le bandeau n'apparaisse pas, un établissement peut :
  - activer « Do Not Track » ou « Global Privacy Control » dans les navigateurs de ses ordinateurs ;
  - activer « Ne pas compter mes visites » dans chaque navigateur ;
  - ou utiliser l'application Windows, qui ne compte rien.

**Pour nous écrire :**
- Un élève n'a pas besoin de nous écrire. Pour une demande qui concerne un élève, un parent ou un enseignant peut écrire à sa place à contact@banalyse.app.
- Si un enfant de moins de 13 ans nous écrit lui-même, nous lui répondons une seule fois. Ensuite, nous effaçons son message et son adresse e-mail. Nous ne les utilisons pour rien d'autre.

**Ordinateurs partagés.**
- Sur un ordinateur partagé, les projets récents et les copies de secours restent dans la session Windows ou le navigateur utilisés : pensez à les effacer.
- Les choix « Ne pas compter mes visites » et « Mesure d'audience détaillée » valent pour le navigateur où ils ont été faits.

### Sécurité

- Le site, les téléchargements, la vérification des mises à jour et les envois à PostHog passent par HTTPS.
- Une mise à jour n'est installée que si sa signature correspond à la clé de Banalyse.
- Les pages de Banalyse n'échangent de données en arrière-plan qu'avec leur propre adresse, servie par l'hébergeur, Vercel, qui reçoit aussi ses comptages de visites. Si vous avez accepté la mesure détaillée, elles échangent aussi avec les serveurs européens de PostHog. Le site est configuré pour bloquer toute autre adresse.
- Les données gardées sur votre appareil sont protégées par votre session Windows ou votre navigateur. Nous n'y avons pas accès.

### Vos droits

Vous pouvez demander :
- l'accès à vos données, et une copie ;
- leur rectification ;
- leur effacement ;
- la limitation de leur traitement ;
- pour les données traitées avec votre accord (PostHog), leur portabilité.

Vous pouvez aussi **retirer votre accord à tout moment**, aussi simplement que vous l'avez donné (voir « Changer d'avis » plus haut).

Écrivez à contact@banalyse.app. Nous répondons dans un délai d'un mois.

Nous ne pouvons pas relier une adresse IP, une visite ou l'identifiant de PostHog à une personne. Sans information de votre part, nous ne pourrons donc souvent pas retrouver de données vous concernant (RGPD, art. 11).

Les données gardées sur votre appareil ne nous parviennent pas. C'est vous, ou l'administrateur de l'ordinateur, qui pouvez les consulter ou les effacer.

### Votre droit d'opposition

Vous pouvez à tout moment vous opposer au traitement de vos données fondé sur notre intérêt légitime, pour des raisons tenant à votre situation.
- **Pour la mesure d'audience de Vercel :**
  - activez « Ne pas compter mes visites » dans les réglages du site (Données et confidentialité) ;
  - ou faites envoyer « Do Not Track » ou « Global Privacy Control » par votre navigateur.
- **Pour PostHog**, qui repose sur votre accord : refusez-le ou retirez votre accord (voir « Changer d'avis »).
- **Pour la vérification des mises à jour :** il suffit de la désactiver dans les réglages de l'application.
- **Pour le reste :** écrivez à contact@banalyse.app.

### Réclamation

Vous pouvez adresser une réclamation à une autorité de protection des données, en particulier celle du pays où vous vivez, où vous travaillez, ou où le problème a eu lieu. La liste des autorités européennes : https://www.edpb.europa.eu/about-edpb/about-edpb/members_fr.

### Contact

Pour toute question, sur vos données ou sur Banalyse : **contact@banalyse.app**.

N'écrivez pas d'informations personnelles dans un espace public, comme GitHub.

### Cette page

Cette politique est publiée sur GitHub. Quand vous la lisez sur github.com, c'est une visite de GitHub, sous sa propre politique (voir « Qui reçoit quoi »).

### Changements

Si cette politique change, la nouvelle version est publiée ici avec sa date. Les versions précédentes restent dans l'historique de ce fichier. Un changement important, comme une nouvelle donnée envoyée, sera aussi signalé dans les notes de version, avant de s'appliquer.

---

## Privacy policy

*Effective 23 December 2026. Previous versions are in this file's history.*

### In short

Banalyse asks nothing about you: no account, no name, no email address. It never sends your files or your measurements: the calculations happen on your device. It has no advertising.

The website counts page views with its host's tool, Vercel, without cookies. You can refuse this count in the website's settings.

The website also offers more detailed visit measurement, with PostHog, **only if you accept**. A banner asks you, and refusing is as easy as accepting.

The Windows application counts nothing.

The personal data involved is technical: your device's IP address, which the website's host and GitHub see, and the visit information described below. If you write to us, we also receive your message.

### Who is responsible

Banalyse is published by an independent developer, under the name "Banalyse". In this policy, "Banalyse", "we" and "us" mean that developer. That developer is responsible for the data processing described here.

Contact for any question about your data: **contact@banalyse.app**

### Which rules we follow

- We follow the General Data Protection Regulation (GDPR).
- For cookies and other trackers, we follow the European rules (the "ePrivacy" directive), taking the CNIL's recommendations as our reference.
- If the law of your country gives you further rights, you keep them.

### Your projects

A saved project is a `.banalyse` file, in the place you choose. What you type or film in a project stays in your files, on your device. We have no access to it.

### The web version

The web version (https://www.banalyse.app, also available at https://banalyse.vercel.app) needs the internet to open. After that, every calculation happens in your browser.

It keeps in your browser, on your device only:
- the recent-projects list (up to 8, each with a copy so it can be reopened);
- recovery copies of unsaved work;
- your language, theme and panel sizes;
- your "Don't count my visits" choice, if you turned it on;
- your answer to the "Detailed visit measurement" question, with its date;
- if you accepted it, PostHog's identifier and state (see below);
- while moving from one tool to another, a copy of the project being passed on.

Banalyse sends none of it, except what PostHog transmits if you accepted it (see below). You can erase all of it by deleting this site's data in your browser. Your choices are then erased too, and the banner will ask you again.

### Website visit counts (Vercel)

The website counts its visits, on all its pages, with its host's tool, **Vercel Web Analytics**. We want to know how many pages are viewed, and where visits come from, to know whether Banalyse is used and to improve the site.

**What is counted.**
- Page views and the number of visitors.
- According to Vercel, the following may be recorded with each page view:
  - the time;
  - the page's address;
  - the site you came from;
  - the approximate country, region and city, worked out from the connection;
  - the operating system, the browser and the type of device (computer, tablet, phone).

**What is not counted.**
- No clicks, nothing you type.
- Your files, measurements and projects are never sent.
- The Windows application (website installer, MSI, Microsoft Store) does not load this tool: it counts nothing.

**How Vercel counts.** According to Vercel:
- Web Analytics uses no cookies;
- it recognises a visitor by a hash computed from the request, reset every day, so a visitor cannot be followed from one day to the next, or from one site to another;
- the data is tied neither to a person nor to an IP address, and is used only for aggregate statistics.

These are Vercel's descriptions: https://vercel.com/docs/analytics/privacy-policy. The script and the counts go through the website's own address (`/_vercel/insights/`), and Vercel receives them.

**How to refuse.**
- In the website's settings, under "Data and privacy" (« Données et confidentialité »), turn on "Don't count my visits". It is off to start with, and kept in that browser, on that device. While it is on, the website does not load Vercel's tool, and PostHog is neither offered nor loaded.
- If your browser sends the "Do Not Track" or "Global Privacy Control" signal, your visits are not counted either.
- The Windows application never counts anything.

### Detailed visit measurement (PostHog), with your consent

On the website only, Banalyse may also use **PostHog**, a more detailed visit-measurement tool. It helps us understand how the website is used, in order to improve it. **It works only if you accept it.**

**You are asked first.**
- Until you answer, a "Detailed visit measurement" banner offers "Accept" or "Refuse", with a link to this policy. The two buttons have the same weight.
- Until you accept, PostHog's code is not loaded and nothing is sent to it.
- You can use the website without answering. The banner then stays on each page.
- Your answer is kept in this browser for 6 months. After that, the banner asks you again. Until you accept again, PostHog is not loaded, and its identifier is erased from this browser.

**When you are never asked.** PostHog is never offered or loaded:
- in the Windows application;
- if your browser sends "Do Not Track" or "Global Privacy Control";
- if you have turned on "Don't count my visits".

**What PostHog receives, if you accept.**
- The pages you open on the website: their address and the page you came from. When you leave a page: how long you stayed and how far you scrolled.
- Clicks on links and buttons, and only those. PostHog knows that a link or button was clicked, and where it sits in the page, but not what is written on it, where the link leads, or its other attributes. Some buttons show the names of your projects or data: that name is not sent.
- Information about your browser: its name and version, the operating system, the type of device, the size of the screen and of the window, the browser's language and the time zone.
- If the link that brought you has them, its campaign parameters (for example `utm_source`).
- A random identifier, kept in this browser's local storage (not in a cookie), to recognise a visitor who comes back with the same browser. And a visit identifier, to group the pages viewed in one visit. For the open tab, PostHog also keeps some information in the browser's session storage.

**What PostHog does not receive.**
- Nothing you type, none of your files, none of your measurements.
- No recording of your sessions, no click maps, no surveys, no experiments, no error or performance capture.
- No person profile: PostHog links your visits to no name, no email address and no account. It only links together the visits made with the same browser, through the random identifier.
- PostHog's code is part of the website: no script is downloaded from PostHog.

**Where the data goes.**
- The data goes to PostHog's servers in the European Union (`https://eu.i.posthog.com`). According to PostHog, this service is hosted in Frankfurt.
- PostHog receives your device's IP address with each transmission. We have set PostHog not to store it with the data. According to PostHog, it may be used in passing, just before it is discarded, to recognise bots.
- PostHog Inc. is a United States company. According to PostHog, its staff and some of its sub-processors may access the data from outside the European Union, for example for support. According to PostHog's data processing agreement, such access then relies on the EU–US Data Privacy Framework, in which PostHog Inc. participates (GDPR, Art. 45), and on the European Commission's standard contractual clauses (GDPR, Art. 46).

**Changing your mind.**
- At any time, choose "Accept" or "Refuse":
  - at the foot of the homepage, the installation page and the test files page, with the "Detailed visit measurement" link;
  - in the tools, in the settings (gear), under "Data and privacy", row "Detailed visit measurement (PostHog)".
- Refusing stops PostHog at once and erases from this browser what PostHog kept there (its `ph_` keys).
- Turning on "Don't count my visits" also stops PostHog and erases those keys.
- Withdrawing your consent does not affect what was sent before. That data carries neither your name nor your email address. Once the identifier is erased, we can no longer find it. It is deleted after the period given in "Why, on what basis, and for how long".

### The Windows application

The Windows application works offline. It keeps on your computer, in its data folder (`%LOCALAPPDATA%\com.banalyse.desktop`):
- the recent-projects list: for each project, the file's location, its name, its title, the tool, when it was last opened and, if there is one, the video's name;
- the state of those files, to notice a change made outside Banalyse;
- recovery copies of unsaved work;
- your settings;
- the data of Windows' display component (WebView2).

For the Microsoft Store copy, Windows keeps this folder inside the application's own folder.

Banalyse sends none of it. Other software may copy this folder under its own settings, for example Windows backup or your school's tools.

To erase this data:
- **Microsoft Store copy**: uninstalling it removes the folder;
- **copy installed from the website**: tick "Delete the application data" when uninstalling, or delete the folder yourself;
- **copy installed by a school (MSI)**: delete the folder, or ask the computer's administrator to.

Your projects stay where you saved them.

### Downloading

The website's installation page (`/installer/`) only gives links. These links lead to GitHub (`github.com/rayanban-bit/banalyse-releases`), and to the Microsoft Store once Banalyse is offered there. Nothing is asked of these services before you click. The download happens on their side, under their own rules (see "Who receives what"). Like the website's other pages, the installation page is counted by Vercel unless you refused it, and by PostHog if you accepted it.

### Updates

- **Microsoft Store copy**: the Store updates it. Banalyse itself never checks for updates and contacts no server.
- **Copy installed from the website**:
  - it checks at most once a day whether a new version exists, by reading a public file on GitHub;
  - the request carries no data about you, but GitHub sees the computer's IP address, as with any website visit;
  - you can turn this check off in the settings (About);
  - if you accept an update, it is downloaded from GitHub and installed only if its signature is Banalyse's.
- **Version for schools (MSI)**: it checks nothing. Whoever manages the computers updates it.
- **"Website" button**: in the application's settings, it opens Banalyse's website in your browser. That is then a visit to the website, described above.

### Cookies

- Banalyse's website sets no cookies.
- According to Vercel, its visit-count tool uses none either.
- PostHog is set to keep its identifier in the browser's local storage, not in a cookie.

The European rules on trackers also cover this local storage. That is why PostHog is loaded only with your consent. The rest of the storage described in "The web version" serves only the service you are using and keeps your choices. No one reads it remotely.

### Who receives what

- **Vercel Inc.** (United States) hosts the website on our behalf.
  - To send you the pages, Vercel receives your device's IP address, the page requested and technical details (browser, time). Vercel may keep this information in its logs, under its own rules.
  - For the visit counts, unless you have refused them, Vercel also receives the visit information described in "Website visit counts (Vercel)", and shows us aggregate statistics.

  We use all of it only to run, protect and improve the website. Vercel's policy: https://vercel.com/legal/privacy-policy.
- **PostHog Inc.** (United States), our processor, only if you accepted detailed visit measurement. It receives on our behalf the information described in "Detailed visit measurement (PostHog), with your consent", on its servers in the European Union, and shows us statistics. For access from outside the European Union, see "Where the data goes". PostHog's policy: https://posthog.com/privacy.
- **GitHub Inc.** (United States) receives your device's IP address:
  - during the update check;
  - when you download the application or an update.

  GitHub acts under its own statement: https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement.
- **Microsoft**:
  - distributes the Microsoft Store copy;
  - provides Windows' display component (WebView2). If the computer lacks it, the website's installer may download it from Microsoft.

  Depending on your Windows settings, Microsoft may receive diagnostic data. For the Store copy, Microsoft may give the publisher aggregate statistics (for example the number of installations or crashes). All of this falls under Microsoft's policy: https://privacy.microsoft.com.
- **Our email provider**: if you write to us, your message goes through it.

We pass your data to no one else. We sell none of it.

### Why, on what basis, and for how long

| Data | Why | Basis | How long |
|---|---|---|---|
| IP address and technical details received by Vercel | To send you the pages and protect the site | Legitimate interest (GDPR Art. 6(1)(f)) | Under Vercel's retention rules |
| Visit information received by Vercel Web Analytics (website only, unless refused) | To know how many pages are viewed and where visits come from, to improve the site | Legitimate interest (GDPR Art. 6(1)(f)) | According to Vercel, the visit hash is reset every day. The statistics are kept under Vercel's rules. |
| Information sent to PostHog, described above, and the IP address received with each transmission (website only, with your consent) | To understand how the website is used and recognise returning visitors, to improve it | Your consent (GDPR Art. 6(1)(a); ePrivacy Directive Art. 5(3)) | In your browser: until you refuse, your consent is more than 6 months old, or you clear the site's data. At PostHog: 12 months after each transmission. According to PostHog, deletion then happens in batches, within about two months. The IP address is not stored. |
| IP address received by GitHub | To check for and download signed updates | Legitimate interest (GDPR Art. 6(1)(f)) | Under GitHub's policy |
| Your messages | To answer you and deal with your request | Legitimate interest (GDPR Art. 6(1)(f)); legal obligation for a request about your rights | As long as it takes to deal with your request; then we delete them |
| Data kept on your device | To make Banalyse work for you | It stays with you: we do not receive it | Until you erase it |

These IP addresses and this visit information are used only to run, protect and update Banalyse, and to measure the website's use in order to improve it. They are never used to contact you, to build a person profile, or for advertising. To make sure of this:
- we use no advertising tools;
- we have no visit measurement other than the two described above;
- we link this data to no other data;
- Banalyse's pages exchange data in the background only with their own address (served by the host, Vercel) and, only if you accepted, with PostHog's European servers.

You do not have to give us any data. Refusing PostHog changes nothing about what the website lets you do. No decision about you is made automatically.

### Pupils, schools and laboratories

Banalyse is made for teaching and research: in collège (middle school), lycée (high school), higher education and laboratories. Children under 13 therefore use it. This part is for them, their parents and their teachers.

> **If you are a pupil.** Banalyse does not ask for your name, your age or your email address. You do not need an account. Your measurements and videos stay in your files: we do not see them. The website counts how many pages are viewed, but it does not ask who you are.
>
> A "Detailed visit measurement" banner may ask whether you accept. If you are under 16, click "Refuse": the website works exactly the same way.
>
> If you do not want to be counted at all, open the website's settings, go to "Data and privacy" and turn on "Don't count my visits".
>
> If you have a question, ask your teacher or a parent. Do not write anything about yourself on a public site, such as GitHub.

**What Banalyse does not do:**
- no account;
- no advertising;
- no visit measurement in the Windows application;
- on the website, only Vercel's page-view counts, which can be refused, and PostHog's detailed visit measurement, only if accepted;
- no person profiles; if PostHog is accepted, it only links visits made with the same browser;
- no exchanges between users;
- no precise location: only the approximate country, region and city that Vercel works out for its statistics.

It asks pupils for no personal information. The personal data involved is the device's IP address, the website's visit information and, only after "Accept", what PostHog receives, as described above.

**The banner and children.**
- Every visitor to the website sees PostHog's banner, pupils included.
- The banner asks those under 16 to refuse. We do not check ages: that would mean collecting more data about children.
- If this were to change, this policy would say so first.

**For schools:**
- A school can use Banalyse without entrusting us with any pupil's personal data.
- What pupils type or film stays in their files, on the school's or the family's devices. We have no access to it.
- So that neither Vercel nor PostHog counts visits, and the banner does not appear, a school can:
  - turn on "Do Not Track" or "Global Privacy Control" in its computers' browsers;
  - turn on "Don't count my visits" in each browser;
  - or use the Windows application, which counts nothing.

**Writing to us:**
- A pupil never needs to write to us. For a request about a pupil, a parent or teacher can write on their behalf to contact@banalyse.app.
- If a child under 13 writes to us directly, we reply once. Then we delete the message and the email address. We use them for nothing else.

**Shared computers.**
- On a shared computer, recent projects and recovery copies stay in the Windows account or browser used: remember to clear them.
- The "Don't count my visits" and "Detailed visit measurement" choices apply to the browser where they were made.

### Security

- The website, the downloads, the update check and the transmissions to PostHog use HTTPS.
- An update is installed only if its signature matches Banalyse's key.
- Banalyse's pages exchange data in the background only with their own address, served by the host, Vercel, which also receives its visit counts. If you accepted detailed visit measurement, they also exchange data with PostHog's European servers. The website is configured to block every other address.
- Data kept on your device is protected by your Windows account or your browser. We have no access to it.

### Your rights

You may ask for:
- access to your data, and a copy;
- its correction;
- its deletion;
- the restriction of its processing;
- for data processed with your consent (PostHog), its portability.

You may also **withdraw your consent at any time**, as easily as you gave it (see "Changing your mind" above).

Write to contact@banalyse.app. We answer within one month.

We cannot link an IP address, a visit or PostHog's identifier to a person. So, without information from you, we will often be unable to find any data about you (GDPR Art. 11).

Data kept on your device does not reach us. You, or the computer's administrator, can see or erase it.

### Your right to object

You may object at any time, on grounds relating to your situation, to the processing of your data based on our legitimate interest.
- **For Vercel's visit counts:**
  - turn on "Don't count my visits" in the website's settings (Data and privacy);
  - or have your browser send "Do Not Track" or "Global Privacy Control".
- **For PostHog**, which relies on your consent: refuse it, or withdraw your consent (see "Changing your mind").
- **For the update check:** simply turn it off in the application's settings.
- **For anything else:** write to contact@banalyse.app.

### Complaints

You may complain to a data-protection authority, in particular the one of the country where you live, where you work, or where the problem took place. The list of European authorities: https://www.edpb.europa.eu/about-edpb/about-edpb/members_en.

### Contact

For any question, about your data or about Banalyse: **contact@banalyse.app**.

Do not put personal information in a public space, such as GitHub.

### This page

This policy is published on GitHub. When you read it on github.com, that is a visit to GitHub, under GitHub's own policy (see "Who receives what").

### Changes

If this policy changes, the new version is published here with its date. Previous versions remain in this file's history. An important change, such as a new piece of data being sent, will also be announced in the release notes before it applies.

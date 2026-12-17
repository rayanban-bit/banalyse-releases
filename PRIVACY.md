# Politique de confidentialité de Banalyse · Banalyse privacy policy

[Français](#politique-de-confidentialité) · [English](#privacy-policy)

---

## Politique de confidentialité

*En vigueur le 17 décembre 2026. Les versions précédentes sont dans l'historique de ce fichier.*

### En bref

Banalyse ne vous demande rien sur vous : pas de compte, pas de nom, pas d'adresse e-mail. Il n'envoie jamais vos fichiers ni vos mesures : les calculs se font sur votre appareil. Il ne fait ni suivi, ni publicité.

Le site web compte les pages vues avec l'outil de son hébergeur, Vercel, sans cookie. Vous pouvez refuser ce comptage dans les réglages du site. Un navigateur qui demande à ne pas être suivi n'est pas compté non plus. L'application Windows ne compte rien.

Les données personnelles en jeu sont techniques : l'adresse IP de votre appareil, que voient l'hébergeur du site et GitHub, et les informations de visite décrites plus bas. Si vous nous écrivez, nous recevons aussi votre message.

### Qui est responsable

Banalyse est publié par un développeur indépendant, sous le nom « Banalyse ». Dans cette politique, « Banalyse » et « nous » désignent ce développeur. C'est lui qui est responsable des traitements de données décrits ici.

Contact pour toute question sur vos données : **contact@banalyse.app**

### Quelles règles nous suivons

- Nous suivons le règlement général sur la protection des données (RGPD).
- Pour les cookies et autres traceurs, nous suivons les règles européennes (directive « vie privée et communications électroniques »), telles que la CNIL les applique en France.
- Si la loi de votre pays vous donne d'autres droits, vous les gardez.

### Vos projets

Un projet enregistré est un fichier `.banalyse`, à l'emplacement que vous choisissez. Ce que vous saisissez ou filmez dans un projet reste dans vos fichiers, sur votre appareil. Nous n'y avons pas accès.

### La version web

La version web (https://banalyse.vercel.app) a besoin d'internet pour s'ouvrir. Ensuite, tous les calculs se font dans votre navigateur. Elle garde dans votre navigateur, sur votre appareil seulement :
- la liste des projets récents (jusqu'à 8, avec une copie de chacun pour pouvoir le rouvrir) ;
- les copies de secours du travail non enregistré ;
- votre langue, votre thème et la taille des panneaux ;
- votre choix « Ne pas compter mes visites », si vous l'avez activé ;
- le temps de passer d'un outil à l'autre, une copie du projet transmis.

Banalyse n'envoie aucune de ces données. Vous pouvez tout effacer en supprimant les données de ce site dans votre navigateur. Votre choix « Ne pas compter mes visites » est alors effacé lui aussi : réactivez-le si besoin.

### Mesure d'audience du site web

Le site web (https://banalyse.vercel.app, sur ses cinq pages) compte ses visites avec l'outil de son hébergeur, **Vercel Web Analytics**. Nous voulons savoir combien de pages sont vues, et d'où viennent les visites, pour savoir si Banalyse est utilisé et améliorer le site.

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
- Dans les réglages du site, rubrique « Données et confidentialité », activez « Ne pas compter mes visites ». Ce choix est désactivé au départ. Il est gardé dans ce navigateur, sur cet appareil. Tant qu'il est activé, le site ne charge pas l'outil de Vercel et vos visites ne sont pas comptées.
- Si votre navigateur envoie le signal « Do Not Track » (« Ne pas me pister ») ou « Global Privacy Control », vos visites ne sont pas comptées non plus.
- L'application Windows, elle, ne compte jamais rien.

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

La page d'installation (https://banalyse.vercel.app/installer/) ne fait que donner des liens. Ces liens mènent vers GitHub (`github.com/rayanban-bit/banalyse-releases`), et vers le Microsoft Store quand Banalyse y est proposé. Rien n'est demandé à ces services avant que vous cliquiez. Le téléchargement se fait chez eux, sous leurs propres règles (voir « Qui reçoit quoi »). Comme les autres pages du site, la page d'installation est comptée dans la mesure d'audience décrite plus haut, sauf si vous l'avez refusée.

### Les mises à jour

- **Copie du Microsoft Store** : elle est mise à jour par le Store. Banalyse lui-même ne vérifie jamais les mises à jour et ne contacte aucun serveur.
- **Copie installée depuis le site** :
  - elle vérifie au plus une fois par jour s'il existe une nouvelle version, en lisant un fichier public sur GitHub ;
  - cette demande ne contient aucune donnée vous concernant, mais GitHub voit l'adresse IP de l'ordinateur, comme pour toute visite d'un site ;
  - vous pouvez désactiver cette vérification dans les réglages (À propos) ;
  - si vous acceptez une mise à jour, elle est téléchargée depuis GitHub, et n'est installée que si sa signature est celle de Banalyse.
- **Version pour les établissements (MSI)** : elle ne vérifie rien. Ceux qui gèrent les ordinateurs la mettent à jour.
- **Bouton « Site web »** : dans les réglages de l'application, il ouvre le site de Banalyse dans votre navigateur. C'est alors une visite du site, décrite ci-dessus, y compris sa mesure d'audience.

### Cookies

Le site de Banalyse ne dépose pas de cookies, et selon Vercel son outil de mesure d'audience n'en utilise pas non plus. Le stockage décrit dans « La version web » sert seulement au service que vous utilisez et à garder votre choix de ne pas être compté. Personne ne le lit à distance.

Le site ne compte pas vos visites si vous avez activé « Ne pas compter mes visites », ou si votre navigateur envoie « Do Not Track » ou « Global Privacy Control ».

### Qui reçoit quoi

- **Vercel Inc.** (États-Unis) héberge le site pour notre compte.
  - Pour vous envoyer les pages, Vercel reçoit l'adresse IP de votre appareil, la page demandée et des informations techniques (navigateur, heure). Vercel peut garder ces informations dans ses journaux (« logs »), selon ses propres règles.
  - Pour la mesure d'audience, sauf si vous l'avez refusée, Vercel reçoit aussi les informations de visite décrites dans « Mesure d'audience du site web », et nous en montre des statistiques globales.

  Nous utilisons tout cela seulement pour faire fonctionner, protéger et améliorer le site. La politique de Vercel : https://vercel.com/legal/privacy-policy.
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

| Données | Pourquoi | Base (RGPD) | Combien de temps |
|---|---|---|---|
| Adresse IP et informations techniques reçues par Vercel | Vous envoyer les pages, protéger le site | Intérêt légitime (art. 6.1.f) | Selon les règles de conservation de Vercel |
| Informations de visite reçues par Vercel Web Analytics (site web seulement, sauf refus) | Savoir combien de pages sont vues et d'où viennent les visites, pour améliorer le site | Intérêt légitime (art. 6.1.f) | Selon Vercel, l'empreinte de visite est remise à zéro chaque jour. Les statistiques sont gardées selon les règles de Vercel. |
| Adresse IP reçue par GitHub | Vérifier et télécharger des mises à jour signées | Intérêt légitime (art. 6.1.f) | Selon la politique de GitHub |
| Vos messages | Vous répondre et traiter votre demande | Intérêt légitime (art. 6.1.f) ; obligation légale pour une demande sur vos droits | Le temps de traiter votre demande ; ensuite, nous les effaçons |
| Données gardées sur votre appareil | Faire fonctionner Banalyse pour vous | Elles restent chez vous : nous ne les recevons pas | Jusqu'à ce que vous les effaciez |

Ces adresses IP et ces informations de visite servent uniquement à faire fonctionner, protéger, mettre à jour Banalyse, et à mesurer la fréquentation du site pour l'améliorer. Elles ne servent jamais à vous contacter, à établir un profil, ni à de la publicité. Pour cela :
- nous n'utilisons aucun outil de publicité, et aucune mesure d'audience en dehors du comptage des pages vues décrit plus haut ;
- nous ne relions ces données à aucune autre ;
- les pages de Banalyse n'échangent de données en arrière-plan qu'avec leur propre adresse, servie par l'hébergeur, Vercel.

Vous n'êtes obligé de nous fournir aucune donnée. Aucune décision n'est prise automatiquement à votre sujet.

### Élèves, écoles et laboratoires

Banalyse est fait pour l'enseignement et la recherche : au collège, au lycée, dans le supérieur et en laboratoire. Des enfants de moins de 13 ans l'utilisent donc. Cette partie s'adresse à eux, à leurs parents et à leurs enseignants.

> **Si tu es élève.** Banalyse ne te demande ni ton nom, ni ton âge, ni ton adresse e-mail. Tu n'as pas besoin de compte. Tes mesures et tes vidéos restent dans tes fichiers : nous ne les voyons pas. Le site compte combien de pages sont vues, mais il ne te demande pas qui tu es. Si tu ne veux pas être compté, ouvre les réglages du site, va dans « Données et confidentialité » et active « Ne pas compter mes visites ». Si tu as une question, demande à ton enseignant ou à un parent. N'écris pas d'informations sur toi sur un site public, comme GitHub.

**Ce que Banalyse ne fait pas :**
- pas de compte ;
- pas de publicité ;
- pas de mesure d'audience dans l'application Windows ; sur le site, seulement le comptage des pages vues décrit plus haut, que l'on peut refuser ;
- pas de profil ;
- pas d'échange entre utilisateurs ;
- pas de localisation précise : seulement le pays, la région et la ville approximatifs que Vercel déduit pour ses statistiques.

Il ne demande aucune information personnelle aux élèves. Les seules données personnelles en jeu sont l'adresse IP de l'appareil et les informations de visite du site, utilisées comme décrit plus haut.

**Pour les établissements :**
- Un établissement peut utiliser Banalyse sans nous confier de données personnelles d'élèves.
- Ce que les élèves saisissent ou filment reste dans leurs fichiers, sur les appareils de l'établissement ou de la famille. Nous n'y avons pas accès.
- Pour qu'aucune visite ne soit comptée, un établissement peut :
  - activer « Ne pas compter mes visites » dans chaque navigateur ;
  - activer « Do Not Track » ou « Global Privacy Control » dans les navigateurs de ses ordinateurs ;
  - ou utiliser l'application Windows, qui ne compte rien.

**Pour nous écrire :**
- Un élève n'a pas besoin de nous écrire. Pour une demande qui concerne un élève, un parent ou un enseignant peut écrire à sa place à contact@banalyse.app.
- Si un enfant de moins de 13 ans nous écrit lui-même, nous lui répondons une seule fois. Ensuite, nous effaçons son message et son adresse e-mail. Nous ne les utilisons pour rien d'autre.

**Accord des parents.** Comme Banalyse ne demande aucune donnée aux enfants, il ne demande pas non plus l'accord d'un parent. Si cela devait changer, cette politique le dirait avant. Nous demanderions alors cet accord quand la loi l'exige.

**Ordinateurs partagés.** Sur un ordinateur partagé, les projets récents et les copies de secours restent dans la session Windows ou le navigateur utilisés : pensez à les effacer. Le choix « Ne pas compter mes visites » vaut pour le navigateur où il a été activé.

### Sécurité

- Le site, les téléchargements et la vérification des mises à jour passent par HTTPS.
- Une mise à jour n'est installée que si sa signature correspond à la clé de Banalyse.
- Les pages de Banalyse n'échangent de données en arrière-plan qu'avec leur propre adresse. Sur le site, cette adresse est servie par l'hébergeur, Vercel, qui reçoit aussi les comptages de visites.
- Les données gardées sur votre appareil sont protégées par votre session Windows ou votre navigateur. Nous n'y avons pas accès.

### Vos droits

Vous pouvez demander :
- l'accès à vos données, et une copie ;
- leur rectification ;
- leur effacement ;
- la limitation de leur traitement.

Écrivez à contact@banalyse.app. Nous répondons dans un délai d'un mois.

Nous ne pouvons pas relier une adresse IP ou une visite à une personne. Sans information de votre part, nous ne pourrons donc souvent pas retrouver de données vous concernant (RGPD, art. 11).

Les données gardées sur votre appareil ne nous parviennent pas. C'est vous, ou l'administrateur de l'ordinateur, qui pouvez les consulter ou les effacer.

### Votre droit d'opposition

Vous pouvez à tout moment vous opposer au traitement de vos données fondé sur notre intérêt légitime, pour des raisons tenant à votre situation.
- **Pour la mesure d'audience du site :**
  - activez « Ne pas compter mes visites » dans les réglages du site (Données et confidentialité) ;
  - ou faites envoyer « Do Not Track » ou « Global Privacy Control » par votre navigateur.
- **Pour la vérification des mises à jour :** il suffit de la désactiver dans les réglages de l'application.
- **Pour le reste :** écrivez à contact@banalyse.app.

### Réclamation

Vous pouvez adresser une réclamation à l'autorité de protection des données de votre pays. En France, c'est la CNIL : https://www.cnil.fr/fr/plaintes.

### Contact

Pour toute question, sur vos données ou sur Banalyse : **contact@banalyse.app**.

N'écrivez pas d'informations personnelles dans un espace public, comme GitHub.

### Cette page

Cette politique est publiée sur GitHub. Quand vous la lisez sur github.com, c'est une visite de GitHub, sous sa propre politique (voir « Qui reçoit quoi »).

### Changements

Si cette politique change, la nouvelle version est publiée ici avec sa date. Les versions précédentes restent dans l'historique de ce fichier. Un changement important, comme une nouvelle donnée envoyée, sera aussi signalé dans les notes de version, avant de s'appliquer.

---

## Privacy policy

*Effective 17 December 2026. Previous versions are in this file's history.*

### In short

Banalyse asks nothing about you: no account, no name, no email address. It never sends your files or your measurements: the calculations happen on your device. It has no tracking and no advertising.

The website counts page views with its host's tool, Vercel, without cookies. You can refuse this count in the website's settings. A browser that asks not to be tracked is not counted either. The Windows application counts nothing.

The personal data involved is technical: your device's IP address, which the website's host and GitHub see, and the visit information described below. If you write to us, we also receive your message.

### Who is responsible

Banalyse is published by an independent developer, under the name "Banalyse". In this policy, "Banalyse", "we" and "us" mean that developer. That developer is responsible for the data processing described here.

Contact for any question about your data: **contact@banalyse.app**

### Which rules we follow

- We follow the General Data Protection Regulation (GDPR).
- For cookies and other trackers, we follow the European rules (the "ePrivacy" directive), as the CNIL applies them in France.
- If the law of your country gives you further rights, you keep them.

### Your projects

A saved project is a `.banalyse` file, in the place you choose. What you type or film in a project stays in your files, on your device. We have no access to it.

### The web version

The web version (https://banalyse.vercel.app) needs the internet to open. After that, every calculation happens in your browser. It keeps in your browser, on your device only:
- the recent-projects list (up to 8, each with a copy so it can be reopened);
- recovery copies of unsaved work;
- your language, theme and panel sizes;
- your "Don't count my visits" choice, if you turned it on;
- while moving from one tool to another, a copy of the project being passed on.

Banalyse sends none of it. You can erase all of it by deleting this site's data in your browser. Your "Don't count my visits" choice is then erased too: turn it on again if needed.

### Website visit counts

The website (https://banalyse.vercel.app, on its five pages) counts its visits with its host's tool, **Vercel Web Analytics**. We want to know how many pages are viewed, and where visits come from, to know whether Banalyse is used and to improve the site.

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
- In the website's settings, under "Data and privacy" (« Données et confidentialité »), turn on "Don't count my visits". It is off to start with. The choice is kept in that browser, on that device. While it is on, the website does not load Vercel's tool, and your visits are not counted.
- If your browser sends the "Do Not Track" or "Global Privacy Control" signal, your visits are not counted either.
- The Windows application never counts anything.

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

The installation page (https://banalyse.vercel.app/installer/) only gives links. These links lead to GitHub (`github.com/rayanban-bit/banalyse-releases`), and to the Microsoft Store once Banalyse is offered there. Nothing is asked of these services before you click. The download happens on their side, under their own rules (see "Who receives what"). Like the website's other pages, the installation page is included in the visit counts described above, unless you have refused them.

### Updates

- **Microsoft Store copy**: the Store updates it. Banalyse itself never checks for updates and contacts no server.
- **Copy installed from the website**:
  - it checks at most once a day whether a new version exists, by reading a public file on GitHub;
  - the request carries no data about you, but GitHub sees the computer's IP address, as with any website visit;
  - you can turn this check off in the settings (About);
  - if you accept an update, it is downloaded from GitHub and installed only if its signature is Banalyse's.
- **Version for schools (MSI)**: it checks nothing. Whoever manages the computers updates it.
- **"Website" button**: in the application's settings, it opens Banalyse's website in your browser. That is then a visit to the website, described above, including its visit counts.

### Cookies

Banalyse's website sets no cookies, and according to Vercel its visit-count tool uses none either. The storage described in "The web version" serves only the service you are using, and keeps your choice not to be counted. No one reads it remotely.

The website does not count your visits if you have turned on "Don't count my visits", or if your browser sends "Do Not Track" or "Global Privacy Control".

### Who receives what

- **Vercel Inc.** (United States) hosts the website on our behalf.
  - To send you the pages, Vercel receives your device's IP address, the page requested and technical details (browser, time). Vercel may keep this information in its logs, under its own rules.
  - For the visit counts, unless you have refused them, Vercel also receives the visit information described in "Website visit counts", and shows us aggregate statistics.

  We use all of it only to run, protect and improve the website. Vercel's policy: https://vercel.com/legal/privacy-policy.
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

| Data | Why | Basis (GDPR) | How long |
|---|---|---|---|
| IP address and technical details received by Vercel | To send you the pages and protect the site | Legitimate interest (Art. 6(1)(f)) | Under Vercel's retention rules |
| Visit information received by Vercel Web Analytics (website only, unless refused) | To know how many pages are viewed and where visits come from, to improve the site | Legitimate interest (Art. 6(1)(f)) | According to Vercel, the visit hash is reset every day. The statistics are kept under Vercel's rules. |
| IP address received by GitHub | To check for and download signed updates | Legitimate interest (Art. 6(1)(f)) | Under GitHub's policy |
| Your messages | To answer you and deal with your request | Legitimate interest (Art. 6(1)(f)); legal obligation for a request about your rights | As long as it takes to deal with your request; then we delete them |
| Data kept on your device | To make Banalyse work for you | It stays with you: we do not receive it | Until you erase it |

These IP addresses and this visit information are used only to run, protect and update Banalyse, and to measure the website's use in order to improve it. They are never used to contact you, to build a profile, or for advertising. To make sure of this:
- we use no advertising tools, and no analytics beyond the page-view counts described above;
- we link this data to no other data;
- Banalyse's pages exchange data in the background only with their own address, served by the host, Vercel.

You do not have to give us any data. No decision about you is made automatically.

### Pupils, schools and laboratories

Banalyse is made for teaching and research: in collège (middle school), lycée (high school), higher education and laboratories. Children under 13 therefore use it. This part is for them, their parents and their teachers.

> **If you are a pupil.** Banalyse does not ask for your name, your age or your email address. You do not need an account. Your measurements and videos stay in your files: we do not see them. The website counts how many pages are viewed, but it does not ask who you are. If you do not want to be counted, open the website's settings, go to "Data and privacy" and turn on "Don't count my visits". If you have a question, ask your teacher or a parent. Do not write anything about yourself on a public site, such as GitHub.

**What Banalyse does not do:**
- no account;
- no advertising;
- no usage analytics in the Windows application; on the website, only the page-view counts described above, which can be refused;
- no profiles;
- no exchanges between users;
- no precise location: only the approximate country, region and city that Vercel works out for its statistics.

It asks pupils for no personal information. The only personal data involved is the device's IP address and the website's visit information, used as described above.

**For schools:**
- A school can use Banalyse without entrusting us with any pupil's personal data.
- What pupils type or film stays in their files, on the school's or the family's devices. We have no access to it.
- So that no visit is counted, a school can:
  - turn on "Don't count my visits" in each browser;
  - turn on "Do Not Track" or "Global Privacy Control" in its computers' browsers;
  - or use the Windows application, which counts nothing.

**Writing to us:**
- A pupil never needs to write to us. For a request about a pupil, a parent or teacher can write on their behalf to contact@banalyse.app.
- If a child under 13 writes to us directly, we reply once. Then we delete the message and the email address. We use them for nothing else.

**Parents' consent.** Since Banalyse asks children for no data, it does not ask for a parent's consent either. If this were to change, this policy would say so first. We would then ask for that consent where the law requires it.

**Shared computers.** On a shared computer, recent projects and recovery copies stay in the Windows account or browser used: remember to clear them. The "Don't count my visits" choice applies to the browser where it was turned on.

### Security

- The website, the downloads and the update check use HTTPS.
- An update is installed only if its signature matches Banalyse's key.
- Banalyse's pages exchange data in the background only with their own address. On the website, that address is served by the host, Vercel, which also receives the visit counts.
- Data kept on your device is protected by your Windows account or your browser. We have no access to it.

### Your rights

You may ask for:
- access to your data, and a copy;
- its correction;
- its deletion;
- the restriction of its processing.

Write to contact@banalyse.app. We answer within one month.

We cannot link an IP address or a visit to a person. So, without information from you, we will often be unable to find any data about you (GDPR Art. 11).

Data kept on your device does not reach us. You, or the computer's administrator, can see or erase it.

### Your right to object

You may object at any time, on grounds relating to your situation, to the processing of your data based on our legitimate interest.
- **For the website's visit counts:**
  - turn on "Don't count my visits" in the website's settings (Data and privacy);
  - or have your browser send "Do Not Track" or "Global Privacy Control".
- **For the update check:** simply turn it off in the application's settings.
- **For anything else:** write to contact@banalyse.app.

### Complaints

You may complain to the data-protection authority of your country. In France, this is the CNIL: https://www.cnil.fr/fr/plaintes.

### Contact

For any question, about your data or about Banalyse: **contact@banalyse.app**.

Do not put personal information in a public space, such as GitHub.

### This page

This policy is published on GitHub. When you read it on github.com, that is a visit to GitHub, under GitHub's own policy (see "Who receives what").

### Changes

If this policy changes, the new version is published here with its date. Previous versions remain in this file's history. An important change, such as a new piece of data being sent, will also be announced in the release notes before it applies.

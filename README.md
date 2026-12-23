# Banalyse — Windows releases

This repository holds the published releases of **Banalyse for Windows**, an analysis program for experimental physics: data analysis, video motion tracking and signal processing. It holds no source code.

**To install Banalyse, go to the website: https://banalyse.vercel.app/installer/**. It names the right file for you, with its size and SHA-256 fingerprint.

Each release offers:

- `Banalyse_X.Y.Z_x64-setup.exe`: the per-user installer, for Windows 10 or 11, 64-bit. It needs no administrator rights.
- `Banalyse_X.Y.Z_x64_fr-FR.msi`: the MSI, which a school's IT department installs for all users.
- `SHA256SUMS.txt`: each file's SHA-256 fingerprint.
- `latest.json` and the `.sig` file: what the application reads to offer its own updates, which it installs only if their signature verifies.

The installers are not yet signed with a code-signing certificate, so Windows SmartScreen may warn before running them. Download them only from the website or this page, and check the SHA-256 fingerprint before running them.

Privacy policy: [PRIVACY.md](PRIVACY.md). Contact: contact@banalyse.app

**Privacy policy updated on 23 December 2026.** The website (not the Windows application) will offer detailed visit measurement with PostHog, only with your consent: a banner asks first, refusing changes nothing, and you can change your mind at any time. Details: [PRIVACY.md](PRIVACY.md).

---

# Banalyse — versions pour Windows

Ce dépôt contient les versions publiées de **Banalyse pour Windows**, un logiciel d'analyse pour la physique expérimentale : analyse de données, chronophotographie et traitement des signaux. Il ne contient pas de code source.

**Pour installer Banalyse, passez par le site : https://banalyse.vercel.app/installer/**. Il indique le bon fichier, avec sa taille et son empreinte SHA-256.

Chaque version contient :

- `Banalyse_X.Y.Z_x64-setup.exe` : l'installateur, pour vous seul, sous Windows 10 ou 11, 64 bits. Il ne demande pas de droits d'administrateur.
- `Banalyse_X.Y.Z_x64_fr-FR.msi` : le MSI, que le service informatique d'un établissement installe pour tous les utilisateurs.
- `SHA256SUMS.txt` : l'empreinte SHA-256 de chaque fichier.
- `latest.json` et le fichier `.sig` : ce que l'application lit pour proposer ses mises à jour, qu'elle n'installe que si leur signature est vérifiée.

Les installateurs ne sont pas encore signés par un certificat de signature de code : Windows SmartScreen peut afficher un avertissement avant de les lancer. Téléchargez-les seulement depuis le site ou cette page, et vérifiez leur empreinte SHA-256 avant de les lancer.

Politique de confidentialité : [PRIVACY.md](PRIVACY.md). Contact : contact@banalyse.app

**Politique de confidentialité mise à jour le 23 décembre 2026.** Le site web (pas l'application Windows) proposera une mesure d'audience détaillée avec PostHog, seulement avec votre accord : un bandeau vous le demande d'abord, refuser ne change rien, et vous pouvez changer d'avis à tout moment. Détails : [PRIVACY.md](PRIVACY.md).

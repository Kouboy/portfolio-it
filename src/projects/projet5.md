---
layout: training-project.njk
tags:
- project
permalink: projet5.html
num: '10'
order: 10
slug: projet5
title: Active Directory / Nextcloud
display: Projet 5 — AD / Nextcloud
category: TRAINING / SYSTEMS
status: VALIDATED
status_class: valid
theme: system
jp: 認証
lede: 'Créer le premier domaine Windows d’un cabinet fictif, centraliser les identités et les droits d’accès, puis intégrer une plateforme collaborative Nextcloud sous Linux.'
tri:
- en: DIRECTORY
  jp: 認証
  fr: Identités
- en: ACCESS
  jp: 制御
  fr: Autorisations
- en: SERVICES
  jp: 接続
  fr: Services
facts:
- label: CONTEXT
  value: OpenClassrooms / Jurisens
- label: SCOPE
  value: '30 collaborateurs ciblés · 3 services'
- label: TOOLS
  value: Windows Server 2022 · Ubuntu 24.04 LTS · Nextcloud
- label: STATE
  value: Projet validé le 26/11/2026
footer_title: REVIEWER EYE / TRAINING NOTE 10
footer_joke: 'Une liaison LDAP qui répond ne suffit pas : encore faut-il que le bon utilisateur puisse se connecter.'
prev:
  file: archos-gamepad2.html
  name: Archos GamePad 2
next:
  file: projet4.html
  name: Projet 4 — Parc / FOG
feature: false
overview: >-
  Jurisens, un cabinet d’avocats fictif de 30 collaborateurs répartis entre avocats, juristes
  et assistants, souhaite remplacer les comptes locaux génériques par une administration
  centralisée. Le laboratoire VirtualBox comporte trois machines : un serveur Windows
  Server 2022, un poste Windows 11 Entreprise et un serveur Ubuntu 24.04.5 LTS.
  L’exercice 1 établit le domaine, la résolution de noms et l’attribution des adresses.
  L’exercice 2 organise l’annuaire et les droits sur les dossiers, applique les stratégies
  de groupe et teste les accès depuis le poste client. L’exercice 3 ajoute Nextcloud
  avec une authentification fondée sur l’annuaire existant. Les 30 collaborateurs constituent
  le besoin du scénario ; la recette utilise trois comptes collaborateurs de test et un compte technique.
skills:
- 'Installer Windows Server 2022 Standard, promouvoir le contrôleur de domaine (AD DS), conserver la politique de mot de passe demandée et configurer DNS (résolution de noms) et DHCP (attribution automatique des adresses IP).'
- 'Organiser les unités d’organisation (OU), groupes globaux et groupes de domaine local ; appliquer AGDLP : comptes → groupes globaux → groupes de domaine local → permissions.'
- 'Créer les partages SMB et permissions NTFS par service ; activer l’énumération basée sur les accès (ABE) et vérifier les droits effectifs de lecture et de modification.'
- 'Configurer les dossiers personnels, le lecteur commun S: par stratégie de groupe (GPO) et la restriction du stockage amovible pour les postes des assistants.'
- 'Joindre Windows 11 au domaine et tester les accès avec les comptes des trois services, dont les refus d’écriture et le blocage du lecteur CD.'
- 'Installer Ubuntu Server 24.04.5 LTS, administrer en SSH, effectuer les mises à jour et rejoindre le domaine avec realmd, SSSD et Kerberos.'
- 'Installer Nextcloud par Snap, activer HTTPS avec certificat autosigné et relier l’application à Active Directory par LDAP, avec un compte technique sans privilège administratif.'
- 'Diagnostiquer le filtre de connexion LDAP manquant : distinguer accès à l’annuaire, recherche des utilisateurs et authentification ; vérifier une connexion réelle au tableau de bord.'
- 'Produire les quatre exports de configuration Windows et Ubuntu, compléter le dossier technique et assembler les sept livrables officiels.'
gallery:
- src: assets/projects/projet5/dns.jpg
  alt: 'Console DNS du serveur de laboratoire affichant la zone directe JURISENS.LEX et les enregistrements des machines et de Nextcloud.'
  label: 'CAPTURE ORIGINALE / 01 · DNS'
  caption: 'La zone DNS directe contient les enregistrements du domaine et de Nextcloud. La configuration de la zone inverse est documentée séparément dans le dossier technique.'
- src: assets/projects/projet5/agdlp.jpg
  alt: 'Propriétés du groupe global des assistants, membre des groupes locaux donnant la modification sur Assistants et la lecture sur Avocats.'
  label: 'CAPTURE ORIGINALE / 02 · AGDLP'
  caption: 'Le groupe global des assistants appartient aux groupes de domaine local Assistants-RW et Avocats-RO. Les permissions sont attribuées aux groupes, pas aux personnes.'
- src: assets/projects/projet5/abe.jpg
  alt: 'Explorateur Windows sur le lecteur réseau S montrant uniquement les dossiers Assistants et Avocats dans la session de test.'
  label: 'CAPTURE ORIGINALE / 03 · ACCÈS EFFECTIFS'
  caption: 'Depuis la session d’un assistant, seuls Assistants et Avocats sont visibles grâce à ABE. La recette vérifie aussi le refus d’écriture dans Avocats.'
- src: assets/projects/projet5/gpo-cd.jpg
  alt: 'Boîte de dialogue Windows indiquant que le lecteur CD D est inaccessible : accès refusé.'
  label: 'CAPTURE ORIGINALE / 04 · GPO'
  caption: 'Le lecteur CD est inaccessible après application de la stratégie de groupe sur le poste des assistants. Ce test prouve le blocage du CD, pas celui de tous les modèles de périphériques USB.'
- src: assets/projects/projet5/ldap.jpg
  alt: 'Onglet Attributs de connexion de Nextcloud montrant le filtre LDAP basé sur samAccountName et le message Configuration valide, connexion établie.'
  label: 'CAPTURE ORIGINALE / 05 · LDAP'
  caption: 'La configuration est validée après correction du filtre de connexion LDAP. Le test de résolution de l’identifiant est distinct de la connexion effective à Nextcloud.'
- src: assets/projects/projet5/nextcloud.jpg
  alt: 'Tableau de bord Nextcloud ouvert avec le compte collaborateur fictif du domaine, après authentification.'
  label: 'CAPTURE ORIGINALE / 06 · NEXTCLOUD'
  caption: 'Le tableau de bord s’ouvre avec l’identité du collaborateur du domaine. Le dossier documente quatre comptes AD reconnus (dont le compte technique), plus l’administrateur local.'
evidence:
- 'Exercice 1 : exports Win_System et Win_Services ; installation de Windows Server, domaine, DNS et DHCP documentés.'
- 'Exercice 2 : structure AD, AGDLP, permissions effectives, lecteurs S: et U: et blocage CD vérifiés depuis le poste client.'
- 'Exercice 3 : Ubuntu membre Kerberos, SSH actif, services Nextcloud et authentification LDAP/AD vérifiés ; deux exports Ubuntu archivés.'
- 'Sept livrables officiels : quatre exports TXT et trois PDF du dossier de suivi. Archive finale contrôlée le 16 novembre ; validation officielle OpenClassrooms notifiée le 26 novembre 2026.'
outcome: >-
  Projet validé par OpenClassrooms. Le laboratoire permet l’administration centralisée
  des identités, des ressources partagées et des stratégies de groupe, ainsi que l’accès
  à Nextcloud avec un compte du domaine. Un incident réel a nécessité une adaptation :
  malgré 281 entrées visibles dans le DN de base, Nextcloud signalait l’absence du
  filtre de connexion LDAP. La sélection de la classe user et de l’attribut de
  connexion sAMAccountName a permis de reconnaître quatre comptes AD, de valider la
  configuration et d’ouvrir une session collaborateur, sans modifier inutilement le
  contrôleur de domaine. Le certificat HTTPS autosigné et la liaison LDAP sur le port
  389 correspondent au laboratoire ; le chiffrement LDAP, la confiance du certificat
  et le périmètre des filtres restent à traiter pour une mise en production.
---

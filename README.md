========================================================================
                      MOOSE LINUX DISTRIBUTION
========================================================================

1. PRÉSENTATION DU PROJET
-------------------------
moose est une itération unique et personnalisée du célèbre système d'exploitation Ubuntu[cite: 19]. Cette distribution combine la stabilité, la sécurité et la convivialité d'Ubuntu avec des ajustements et des fonctionnalités soigneusement sélectionnés pour répondre aux attentes des utilisateurs.

2. ÉQUIPE ET ENCADREMENT
------------------------
Préparé par :
- Elamrani Mariem 
- Bakadiri Widad 
- Lasfar Moussa 
- Ouhra Oumayma 
- Rachdaoui Rachida 

3. ARCHITECTURE DU SYSTÈME
--------------------------
Le système repose sur une hiérarchie de fichiers optimisée:
- /(Root) : La racine du système.
- /var : Gère les logs et les sauvegardes avec les sous-dossiers:
    * history : Contient 'user-activity-log' et 'system-stats-log'.
    * pac : Gestion des paquets.
    * backup : Sauvegardes du système.
    * users : Contient les fichiers de log, le journal et les métadonnées.

4. COMMANDES PERSONNALISÉES (IDcommands)
----------------------------------------
La distribution inclut des outils spécifiques pour améliorer l'expérience:

* ADMINISTRATION & SYSTÈME :
  - IDautoupt : Actualise les paquets installés et supprime les inutiles.
  - IDresrc-mnt : Affiche les statistiques d'utilisation CPU, mémoire et disque (Tkinter).
  - IDtaskmanger : Affiche les processus en cours d'exécution.
  - IDuser_id : Affiche les informations de l'utilisateur.

* SÉCURITÉ :
  - IDencrypt : Chiffrer ou déchiffrer un fichier (cryptography).
  - IDVPN : Pour se connecter à un serveur via OpenVPN.
  - IDistrong : Évaluer la robustesse d'un mot de passe.

* UTILITAIRES & MULTIMÉDIA :
  - IDassistant : Interprète de commandes vocales (speech-recognizer).
  - IDweather : Affiche la météo d'une ville de manière détaillée (curl).
  - IDrecord : Enregistre l'audio et sauvegarde en fichier WAV (sounddevice).
  - IDhide/IDunhide : Masquer ou restaurer un fichier ou répertoire.

5. PROCESSUS DE FABRICATION (DEBOOTSTRAP)
-----------------------------------------
Le projet a été réalisé via les étapes suivantes:
1. Installation des outils (binutils, debootstrap, xorriso, grub-pc-bin).
2. Création de répertoire et montage des dossiers nécessaires (/dev, /run).
3. Accès au chroot et configuration des dépôts/sources.
4. Installation de systemd et des paquets Live System (sudo, network-manager...).
5. Installation du kernel (linux-generic) et de l'installateur graphique (ubiquity).
6. Installation du gestionnaire de fenêtres et des applications (VSC, Chrome, Vim).
7. Nettoyage de l'environnement chroot (démontage des dossiers).

6. INSTALLATION DE L'IMAGE ISO
------------------------------
Pour installer l'image ISO de moose, veuillez utiliser le lien suivant :
https://drive.google.com/file/d/1KmTJE1XMSgIUv0a6L8frT9rSY4VHkoOp/view?usp=sharing

========================================================================

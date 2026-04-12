```json
{
  "categories": [ "General", "Installation", "Usage", "Compatibility" ],
  "entries": [
    {
      "id": "faq-1",
      "category": "General",
      "featured": true,
      "question": {
        "fr": "Qu'est-ce que le module MailCategory ?",
        "nl": "What is the MailCategory add-in?"
      },
      "answer": {
        "fr": "MailCategory est un module complémentaire pour Outlook (version bureau classique) qui vous permet de classer rapidement vos e-mails selon les catégories définies par votre organisation. Il s'intègre directement dans le ruban Outlook et fonctionne avec votre messagerie Exchange interne.",
        "nl": "MailCategory is an add-in for Outlook (classic desktop version) that lets you quickly classify your emails according to the categories defined by your organisation. It integrates directly into the Outlook ribbon and works with your internal Exchange mail server."
      },
      "tags": [ "general", "overview" ]
    },
    {
      "id": "faq-2",
      "category": "Compatibility",
      "featured": true,
      "question": {
        "fr": "Avec quel logiciel de messagerie fonctionne MailCategory ?",
        "nl": "Which email software does MailCategory work with?"
      },
      "answer": {
        "fr": "MailCategory fonctionne uniquement avec Outlook classique installé sur votre ordinateur Windows. Il n'est pas disponible sur :\n• Le webmail (OWA) accessible depuis un navigateur\n• Le nouvel Outlook pour Windows\n• Outlook sur Mac\n\nSi vous utilisez l'un de ces clients, consultez la section « Compatibilité » pour en savoir plus.",
        "nl": "MailCategory only works with classic Outlook installed on your Windows computer. It is not available on:\n• Webmail (OWA) accessed from a browser\n• The new Outlook for Windows\n• Outlook on Mac\n\nIf you use one of these clients, see the Compatibility section for more information."
      },
      "tags": [ "compatibility", "outlook", "owa" ]
    },
    {
      "id": "faq-3",
      "category": "Installation",
      "featured": true,
      "question": {
        "fr": "Comment installer le module ?",
        "nl": "How do I install the add-in?"
      },
      "answer": {
        "fr": "1. Rendez-vous sur la page Installation de ce site.\n2. Téléchargez le fichier de configuration (manifeste).\n3. Suivez le guide d'installation pas à pas.\n\nAssurez-vous d'être connecté au réseau interne de votre organisation pendant l'installation. En cas de difficulté, contactez le Service Desk.",
        "nl": "1. Go to the Installation page on this website.\n2. Download the configuration file (manifest).\n3. Follow the step-by-step installation guide.\n\nMake sure you are connected to your organisation's internal network during installation. If you have difficulties, contact the Service Desk."
      },
      "tags": [ "installation", "setup" ]
    },
    {
      "id": "faq-4",
      "category": "Installation",
      "featured": false,
      "question": {
        "fr": "Le module n'apparaît plus dans le ruban Outlook, que faire ?",
        "nl": "The add-in no longer appears in the Outlook ribbon — what should I do?"
      },
      "answer": {
        "fr": "1. Fermez complètement Outlook et relancez-le.\n2. Si le problème persiste, ouvrez Outlook en tant qu'administrateur : clic droit sur l'icône Outlook → « Exécuter en tant qu'administrateur ».\n3. Allez dans Fichier → Options → Compléments → Gérer les compléments COM.\n4. Vérifiez que MailCategory est coché. S'il apparaît comme désactivé, cliquez sur « Activer ».\n5. Si le problème persiste après ces étapes, désinstallez puis réinstallez le module en suivant le guide d'installation.",
        "nl": "1. Fully close Outlook and reopen it.\n2. If the issue persists, open Outlook as administrator: right-click the Outlook icon → 'Run as administrator'.\n3. Go to File → Options → Add-ins → Manage COM Add-ins.\n4. Check that MailCategory is ticked. If it appears as disabled, click 'Enable'.\n5. If the problem continues after these steps, uninstall and reinstall the add-in using the installation guide."
      },
      "tags": [ "installation", "troubleshooting", "ribbon" ]
    },
    {
      "id": "faq-5",
      "category": "Usage",
      "featured": false,
      "question": {
        "fr": "Puis-je utiliser le module sans connexion réseau ?",
        "nl": "Can I use the add-in without a network connection?"
      },
      "answer": {
        "fr": "Oui, les fonctions de base de catégorisation sont disponibles hors ligne grâce au cache local d'Outlook. Cependant, certaines opérations nécessitant une synchronisation avec le serveur de messagerie (par exemple, la mise à jour de la liste de catégories) peuvent être temporairement indisponibles jusqu'au rétablissement de la connexion.",
        "nl": "Yes, the basic categorisation functions are available offline thanks to Outlook's local cache. However, some operations that require synchronisation with the mail server (for example, updating the category list) may be temporarily unavailable until the connection is restored."
      },
      "tags": [ "offline", "network", "usage" ]
    },
    {
      "id": "faq-6",
      "category": "Compatibility",
      "featured": false,
      "question": {
        "fr": "Pourquoi le module n'est-il pas disponible sur le webmail (OWA) ?",
        "nl": "Why is the add-in not available on webmail (OWA)?"
      },
      "answer": {
        "fr": "Notre infrastructure de messagerie interne (Exchange 2019) ne prend pas en charge les fonctions de catégorisation dans un navigateur web. MailCategory nécessite des capacités techniques uniquement disponibles dans Outlook classique sur Windows. Pour une explication plus détaillée des contraintes techniques, consultez la page « Pourquoi Outlook Desktop ? ».",
        "nl": "Our internal mail infrastructure (Exchange 2019) does not support categorisation features in a web browser. MailCategory requires technical capabilities only available in classic Outlook on Windows. For a more detailed explanation of the technical constraints, see the 'Why Outlook Desktop?' page."
      },
      "tags": [ "compatibility", "owa", "webmail" ]
    },
    {
      "id": "faq-7",
      "category": "Usage",
      "featured": false,
      "question": {
        "fr": "Quelles catégories sont disponibles dans le module ?",
        "nl": "What categories are available in the add-in?"
      },
      "answer": {
        "fr": "Les catégories affichées dans le module sont définies par votre organisation et peuvent varier selon votre profil utilisateur. Elles sont chargées automatiquement depuis le serveur de messagerie et s'affichent dans le panneau du module dans Outlook.\n\nSi vous souhaitez ajouter, modifier ou supprimer une catégorie, veuillez en faire la demande auprès du Service Desk.",
        "nl": "The categories shown in the add-in are defined by your organisation and may vary depending on your user profile. They are loaded automatically from the mail server and displayed in the add-in panel within Outlook.\n\nIf you would like to add, modify or remove a category, please submit a request to the Service Desk."
      },
      "tags": [ "usage", "categories" ]
    },
    {
      "id": "faq-8",
      "category": "General",
      "featured": false,
      "question": {
        "fr": "Qui contacter en cas de problème avec le module ?",
        "nl": "Who should I contact if I have a problem with the add-in?"
      },
      "answer": {
        "fr": "En cas de problème, ouvrez un ticket auprès du Service Desk interne en indiquant :\n• Votre version d'Outlook (Fichier → Compte Office → À propos d'Outlook)\n• Le message d'erreur exact, si applicable\n• Les étapes qui ont conduit au problème\n\nVous pouvez également consulter la section « Problèmes connus » de cette page pour voir si votre problème est déjà répertorié.",
        "nl": "If you have a problem, open a ticket with the internal Service Desk and include:\n• Your Outlook version (File → Office Account → About Outlook)\n• The exact error message, if applicable\n• The steps that led to the problem\n\nYou can also check the 'Known Issues' section on this page to see if your problem is already listed."
      },
      "tags": [ "support", "contact", "servicedesk" ]
    }
  ],
  "knownIssues": [
    {
      "id": "issue-1",
      "title": {
        "fr": "Le module est automatiquement désactivé par Outlook",
        "nl": "The add-in is automatically disabled by Outlook"
      },
      "description": {
        "fr": "Outlook peut désactiver automatiquement des modules complémentaires s'il détecte qu'ils ralentissent son démarrage. Ce comportement est géré nativement par Outlook pour protéger l'expérience utilisateur.",
        "nl": "Outlook may automatically disable add-ins if it detects that they slow down its startup. This behaviour is managed natively by Outlook to protect the user experience."
      },
      "workaround": {
        "fr": "Allez dans Fichier → Options → Compléments → Gérer les compléments COM désactivés. Sélectionnez MailCategory et cliquez sur « Activer ». Si le problème se reproduit régulièrement, signalez-le au Service Desk.",
        "nl": "Go to File → Options → Add-ins → Manage Disabled COM Add-ins. Select MailCategory and click 'Enable'. If the problem recurs regularly, report it to the Service Desk."
      },
      "status": "Investigating",
      "fixedInVersion": null
    },
    {
      "id": "issue-2",
      "title": {
        "fr": "La couleur de catégorie n'apparaît pas immédiatement dans la liste des e-mails",
        "nl": "The category colour does not appear immediately in the email list"
      },
      "description": {
        "fr": "Après avoir appliqué une catégorie, il peut s'écouler quelques secondes avant que la couleur correspondante apparaisse dans la liste des e-mails Outlook. Ce délai est lié à la synchronisation avec le serveur de messagerie.",
        "nl": "After applying a category, it may take a few seconds before the corresponding colour appears in the Outlook email list. This delay is related to synchronisation with the mail server."
      },
      "workaround": {
        "fr": "Patientez quelques secondes ou appuyez sur F5 pour actualiser manuellement l'affichage.",
        "nl": "Wait a few seconds or press F5 to manually refresh the view."
      },
      "status": "Investigating",
      "fixedInVersion": null
    }
  ],
  "improvements": [
    {
      "id": "imp-1",
      "title": {
        "fr": "Raccourcis clavier pour la catégorisation rapide",
        "nl": "Keyboard shortcuts for quick categorisation"
      },
      "description": {
        "fr": "Permettre aux utilisateurs de définir des touches de raccourci pour appliquer directement une catégorie sans ouvrir le panneau du module.",
        "nl": "Allow users to define shortcut keys to apply a category directly without opening the add-in panel."
      },
      "status": "NiceToHave"
    },
    {
      "id": "imp-2",
      "title": {
        "fr": "Catégorisation de plusieurs e-mails en une seule action",
        "nl": "Categorise multiple emails in a single action"
      },
      "description": {
        "fr": "Sélectionner plusieurs e-mails dans Outlook et leur appliquer une catégorie en une seule action, pour traiter rapidement de gros volumes.",
        "nl": "Select multiple emails in Outlook and apply a category to them in a single action, to quickly process large volumes."
      },
      "status": "NiceToHave"
    },
    {
      "id": "imp-3",
      "title": {
        "fr": "Accès rapide aux catégories récemment utilisées",
        "nl": "Quick access to recently used categories"
      },
      "description": {
        "fr": "Afficher un historique des dernières catégories appliquées pour retrouver rapidement les plus fréquentes sans parcourir toute la liste.",
        "nl": "Display a history of the last categories applied to quickly find the most frequent ones without scrolling through the full list."
      },
      "status": "NiceToHave"
    }
  ]
}

```
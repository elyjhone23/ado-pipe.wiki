```json
{
  "categories": [ "General", "Installation", "Usage", "Compatibilité", "Dépannage" ],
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
      "category": "Compatibilité",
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
        "fr": "1. Fermez complètement Outlook et relancez-le.\n2. Si le problème persiste, ouvrez Outlook en tant qu'administrateur : clic droit sur l'icône Outlook → « Exécuter en tant qu'administrateur ».\n3. Allez dans Fichier → Options → Compléments → Gérer les compléments COM.\n4. Vérifiez que MailCategory est coché. S'il apparaît comme désactivé, cliquez sur « Activer ».\n5. Si le problème persiste, désinstallez puis réinstallez le module en suivant le guide d'installation.",
        "nl": "1. Fully close Outlook and reopen it.\n2. If the issue persists, open Outlook as administrator: right-click the Outlook icon → 'Run as administrator'.\n3. Go to File → Options → Add-ins → Manage COM Add-ins.\n4. Check that MailCategory is ticked. If it appears as disabled, click 'Enable'.\n5. If the problem continues, uninstall and reinstall the add-in using the installation guide."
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
      "category": "Compatibilité",
      "featured": false,
      "question": {
        "fr": "Pourquoi le module n'est-il pas disponible sur le webmail (OWA) ?",
        "nl": "Why is the add-in not available on webmail (OWA)?"
      },
      "answer": {
        "fr": "Notre infrastructure de messagerie interne (Exchange 2019) ne prend pas en charge les fonctions de catégorisation dans un navigateur web. MailCategory nécessite des capacités techniques uniquement disponibles dans Outlook classique sur Windows. Pour une explication plus détaillée, consultez la page « Pourquoi Outlook Desktop ? ».",
        "nl": "Our internal mail infrastructure (Exchange 2019) does not support categorisation features in a web browser. MailCategory requires technical capabilities only available in classic Outlook on Windows. For a more detailed explanation, see the 'Why Outlook Desktop?' page."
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
    },
    {
      "id": "faq-9",
      "category": "Dépannage",
      "featured": true,
      "question": {
        "fr": "Le module apparaît en double et bloque l'envoi de mes e-mails. Que faire ?",
        "nl": "The add-in appears twice and is blocking my email sending. What should I do?"
      },
      "answer": {
        "fr": "Ce problème survient lorsque deux versions du module sont installées simultanément — par exemple si vous faisiez partie du groupe de test qui possédait déjà l'ancienne version et que la nouvelle version stable a été déployée par-dessus, ou simplement si le module a été installé deux fois.\n\nDans un premier temps :\n1. Fermez complètement Outlook.\n2. Redémarrez votre PC.\n3. Relancez Outlook.\n\nCette manipulation résout le problème dans la grande majorité des cas.\n\nSi le problème persiste, créez un ticket auprès du Service Desk en précisant que le module apparaît en double dans votre ruban Outlook.",
        "nl": "This problem occurs when two versions of the add-in are installed at the same time — for example if you were part of the test group that already had the old version and the new stable version was deployed on top of it, or simply if the add-in was installed twice.\n\nFirst:\n1. Close Outlook completely.\n2. Restart your PC.\n3. Relaunch Outlook.\n\nThis resolves the problem in the vast majority of cases.\n\nIf the problem persists, create a Service Desk ticket specifying that the add-in appears twice in your Outlook ribbon."
      },
      "tags": [ "troubleshooting", "duplicate", "sending", "installation" ]
    },
    {
      "id": "faq-10",
      "category": "Dépannage",
      "featured": true,
      "question": {
        "fr": "Je ne vois pas le module (icône enveloppe rouge) dans mon Outlook. Pourquoi ?",
        "nl": "I cannot see the add-in (red envelope icon) in my Outlook. Why?"
      },
      "answer": {
        "fr": "MailCategory s'affiche uniquement en mode édition, c'est-à-dire lorsque vous rédigez un nouveau message, répondez à un e-mail ou le transférez. Il n'apparaît pas sur la page d'accueil d'Outlook.\n\nSi vous ne le voyez pas en mode édition, suivez les étapes correspondant à votre situation :\n\n• PC au bureau (pas via Horizon, pas en province) :\nVérifiez dans le Software Center que le module est bien installé. S'il est absent, c'est qu'il n'a pas encore été déployé sur votre poste — créez un ticket au Service Desk.\n\n• Via Horizon ou poste en province :\nFermez Horizon, déconnectez-vous puis reconnectez-vous, relancez Outlook et commencez à rédiger un e-mail. Si le module n'apparaît toujours pas, contactez le Service Desk.",
        "nl": "MailCategory only displays in editing mode — that is, when you are composing a new message, replying to an email or forwarding it. It does not appear on the Outlook home page.\n\nIf you cannot see it in editing mode, follow the steps for your situation:\n\n• Office PC (not via Horizon, not a remote office):\nCheck in Software Center that the add-in is installed. If it is missing, it has not yet been deployed to your device — create a Service Desk ticket.\n\n• Via Horizon or remote office:\nClose Horizon, sign out then sign back in, relaunch Outlook and start composing an email. If the add-in still does not appear, contact the Service Desk."
      },
      "tags": [ "visibility", "horizon", "software-center", "editing-mode", "troubleshooting" ]
    },
    {
      "id": "faq-11",
      "category": "Usage",
      "featured": false,
      "question": {
        "fr": "La couleur de la catégorie dans ma boîte d'envoi ne correspond pas à celle du module.",
        "nl": "The category colour in my sent items does not match the one in the add-in."
      },
      "answer": {
        "fr": "Il peut y avoir de légères différences de contraste entre la couleur affichée dans l'en-tête du corps de l'e-mail et celle visible dans votre boîte d'envoi. Il s'agit bien de la même couleur de catégorie (gris, bleu, orange, rouge, etc.) — la différence est purement visuelle et n'a aucun impact sur la catégorisation de votre e-mail.\n\nCette variation est due à l'absence des codes couleur exacts utilisés par Outlook. Une correction est prévue dans une version future.",
        "nl": "There may be slight contrast differences between the colour shown in the email body header and the one visible in your sent items. It is the same category colour (grey, blue, orange, red, etc.) — the difference is purely visual and has no impact on the categorisation of your email.\n\nThis variation is due to the lack of exact colour codes used by Outlook. A correction is planned for a future version."
      },
      "tags": [ "color", "category", "sent", "display" ]
    },
    {
      "id": "faq-12",
      "category": "Usage",
      "featured": false,
      "question": {
        "fr": "Puis-je modifier le style du texte de catégorie dans l'en-tête de mon e-mail ?",
        "nl": "Can I change the style of the category text in my email header?"
      },
      "answer": {
        "fr": "Oui, vous pouvez modifier le style (police, taille, gras, italique…) du texte de catégorie. Cependant, ne modifiez pas le texte lui-même : la validation lors de l'envoi porte sur le contenu du texte, pas sur son mise en forme.\n\nSi vous avez modifié le texte par erreur, resélectionnez simplement la catégorie dans le module — il remettra automatiquement le texte au bon format. Nous vous recommandons donc d'éviter toute modification manuelle du texte de catégorie.",
        "nl": "Yes, you can change the style (font, size, bold, italic…) of the category text. However, do not modify the text itself: validation at send time is based on the text content, not its formatting.\n\nIf you have accidentally changed the text, simply reselect the category in the add-in — it will automatically restore the correct text format. We therefore recommend avoiding any manual modification of the category text."
      },
      "tags": [ "style", "format", "category-text", "usage" ]
    },
    {
      "id": "faq-13",
      "category": "Dépannage",
      "featured": true,
      "question": {
        "fr": "L'envoi de mon e-mail est bloqué alors que j'ai bien sélectionné une catégorie.",
        "nl": "My email sending is blocked even though I have selected a category."
      },
      "answer": {
        "fr": "Consultez attentivement le message d'erreur affiché par le module. Dans la plupart des cas, l'envoi est bloqué parce que le texte de catégorisation dans l'objet ou dans l'en-tête du corps du mail a été modifié manuellement.\n\nPour corriger cela :\n1. Resélectionnez la catégorie dans le module — il rétablira le texte correct.\n2. Si certaines parties de l'ancienne catégorie apparaissent en double, supprimez-les manuellement.\n3. Réessayez d'envoyer votre e-mail.\n\nSi le problème persiste après cette manipulation, contactez le Service Desk.",
        "nl": "Read the error message displayed by the add-in carefully. In most cases, sending is blocked because the categorisation text in the subject or the email body header has been manually modified.\n\nTo fix this:\n1. Reselect the category in the add-in — it will restore the correct text.\n2. If parts of the previous category appear duplicated, delete them manually.\n3. Try sending your email again.\n\nIf the problem persists after these steps, contact the Service Desk."
      },
      "tags": [ "blocked", "sending", "categorization", "troubleshooting" ]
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
    },
    {
      "id": "issue-3",
      "title": {
        "fr": "La police de l'e-mail change dans certains cas lors d'une réponse",
        "nl": "The email font changes in some cases when replying"
      },
      "description": {
        "fr": "Dans certaines situations, la police utilisée dans le corps de l'e-mail peut changer lors d'une réponse à un message. Ce comportement est intermittent et n'affecte pas la catégorisation ni l'envoi.",
        "nl": "In some situations, the font used in the email body may change when replying to a message. This behaviour is intermittent and does not affect categorisation or sending."
      },
      "workaround": {
        "fr": "Resélectionnez manuellement la police souhaitée dans le corps de votre e-mail. Un correctif est prévu dans une version future.",
        "nl": "Manually reselect the desired font in your email body. A fix is planned for a future version."
      },
      "status": "Investigating",
      "fixedInVersion": null
    },
    {
      "id": "issue-4",
      "title": {
        "fr": "Une balise <<TAG_REPLY>> apparaît dans le corps de l'e-mail en cours de rédaction lors d'une réponse",
        "nl": "A <<TAG_REPLY>> tag appears in the email body when composing a reply"
      },
      "description": {
        "fr": "Dans certains cas, une balise technique <<TAG_REPLY>> peut apparaître de façon inattendue dans le corps de l'e-mail lors d'une réponse. Ce texte ne doit pas être envoyé et doit être supprimé manuellement.",
        "nl": "In some cases, a technical <<TAG_REPLY>> tag may appear unexpectedly in the email body when composing a reply. This text should not be sent and must be deleted manually."
      },
      "workaround": {
        "fr": "Supprimez manuellement le texte <<TAG_REPLY>> avant d'envoyer votre e-mail. Un correctif est prévu dans une version future.",
        "nl": "Manually delete the <<TAG_REPLY>> text before sending your email. A fix is planned for a future version."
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
    },
    {
      "id": "imp-4",
      "title": {
        "fr": "Ajustement des couleurs de catégorie pour correspondre exactement à celles d'Outlook",
        "nl": "Adjust category colours to exactly match those used by Outlook"
      },
      "description": {
        "fr": "Utiliser les codes couleur exacts d'Outlook pour l'en-tête du corps du mail, afin d'éliminer les légères différences de contraste actuellement visibles entre l'en-tête et la boîte d'envoi.",
        "nl": "Use the exact Outlook colour codes for the email body header, to eliminate the slight contrast differences currently visible between the header and the sent items."
      },
      "status": "NiceToHave"
    }
  ]
}


```
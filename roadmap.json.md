```json
[
  {
    "id": "feat-telemetry",
    "category": "Monitoring",
    "status": "Planned",
    "stakeholderValidationRequired": false,
    "plannedDate": "2026-09-01",
    "targetDate": null,
    "completedDate": null,
    "title": {
      "fr": "Rapports automatiques d'erreurs et de performance",
      "nl": "Automatic error and performance reports"
    },
    "description": {
      "fr": "Le module enverra automatiquement des rapports techniques (erreurs, avertissements, statistiques d'utilisation) à l'équipe de support. Cela permettra de détecter et corriger les problèmes de façon proactive, sans que vous ayez à signaler manuellement chaque incident.",
      "nl": "The add-in will automatically send technical reports (errors, warnings, usage statistics) to the support team. This will allow problems to be detected and fixed proactively, without you having to manually report each incident."
    },
    "rationale": null
  },
  {
    "id": "feat-officejs",
    "category": "Compatibilité",
    "status": "UnderEvaluation",
    "stakeholderValidationRequired": true,
    "plannedDate": null,
    "targetDate": null,
    "completedDate": null,
    "title": {
      "fr": "Compatibilité avec toutes les versions d'Outlook",
      "nl": "Compatibility with all Outlook versions"
    },
    "description": {
      "fr": "Nous étudions la possibilité de rendre MailCategory disponible sur toutes les versions d'Outlook : webmail (OWA), le nouvel Outlook, et Outlook sur Mac. Cela nécessiterait une refonte technique importante du module.",
      "nl": "We are exploring the possibility of making MailCategory available on all versions of Outlook: webmail (OWA), the new Outlook, and Outlook on Mac. This would require a significant technical overhaul of the add-in."
    },
    "rationale": {
      "fr": "Cette évolution dépend d'une mise à niveau de notre infrastructure de messagerie, qui ne supporte pas encore les technologies requises. Elle est également soumise à la validation des parties prenantes avant tout développement.",
      "nl": "This evolution depends on an upgrade to our mail infrastructure, which does not yet support the required technologies. It is also subject to stakeholder validation before any development begins."
    }
  },
  {
    "id": "feat-keyboard",
    "category": "Ergonomie",
    "status": "UnderEvaluation",
    "stakeholderValidationRequired": true,
    "plannedDate": null,
    "targetDate": null,
    "completedDate": null,
    "title": {
      "fr": "Raccourcis clavier configurables",
      "nl": "Configurable keyboard shortcuts"
    },
    "description": {
      "fr": "Possibilité d'attribuer des touches de raccourci à vos catégories les plus utilisées pour classer vos e-mails encore plus rapidement, sans avoir à ouvrir le panneau du module.",
      "nl": "Ability to assign shortcut keys to your most frequently used categories to classify emails even faster, without having to open the add-in panel."
    },
    "rationale": null
  },
  {
    "id": "feat-autocategorize",
    "category": "Ergonomie",
    "status": "UnderEvaluation",
    "stakeholderValidationRequired": true,
    "plannedDate": null,
    "targetDate": null,
    "completedDate": null,
    "title": {
      "fr": "Catégorisation automatique des e-mails",
      "nl": "Automatic email categorisation"
    },
    "description": {
      "fr": "Définir des règles simples (expéditeur, objet, mots-clés…) pour que certains e-mails soient automatiquement classés dès leur réception, sans action manuelle de votre part.",
      "nl": "Define simple rules (sender, subject, keywords…) so that certain emails are automatically classified upon receipt, without any manual action on your part."
    },
    "rationale": null
  },
  {
    "id": "feat-batch",
    "category": "Ergonomie",
    "status": "UnderEvaluation",
    "stakeholderValidationRequired": true,
    "plannedDate": null,
    "targetDate": null,
    "completedDate": null,
    "title": {
      "fr": "Classer plusieurs e-mails en une seule action",
      "nl": "Classify multiple emails in one action"
    },
    "description": {
      "fr": "Sélectionner plusieurs e-mails dans Outlook et leur appliquer une catégorie en un seul clic, pour traiter rapidement de gros volumes de messages entrants.",
      "nl": "Select multiple emails in Outlook and apply a category to them in a single click, to quickly process large volumes of incoming messages."
    },
    "rationale": null
  },
  {
    "id": "feat-db",
    "category": "Infrastructure",
    "status": "Done",
    "stakeholderValidationRequired": false,
    "plannedDate": "2026-04-01",
    "targetDate": "2026-04-15",
    "completedDate": "2026-04-12",
    "title": {
      "fr": "Contenu du site géré par base de données",
      "nl": "Website content managed by database"
    },
    "description": {
      "fr": "Le contenu du site (FAQ, notes de version, roadmap, demandes de fonctionnalités) est désormais stocké dans une base de données. Cela permet de mettre à jour le contenu sans redémarrer le serveur et prépare une migration future vers PostgreSQL.",
      "nl": "The website content (FAQ, release notes, roadmap, feature requests) is now stored in a database. This allows content to be updated without restarting the server and prepares for a future migration to PostgreSQL."
    },
    "rationale": null
  },
  {
    "id": "feat-webmail",
    "category": "Compatibilité",
    "status": "WontImplement",
    "stakeholderValidationRequired": false,
    "plannedDate": null,
    "targetDate": null,
    "completedDate": null,
    "title": {
      "fr": "Support du webmail (OWA)",
      "nl": "Webmail (OWA) support"
    },
    "description": {
      "fr": "Rendre le module de catégorisation disponible dans Outlook Web App (OWA), la version navigateur de la messagerie.",
      "nl": "Make the categorisation add-in available in Outlook Web App (OWA), the browser-based version of the mail system."
    },
    "rationale": {
      "fr": "Notre serveur de messagerie interne (Exchange 2019) ne prend pas en charge les technologies requises pour faire fonctionner MailCategory dans un navigateur. Cette fonctionnalité ne pourra être envisagée qu'en cas de migration vers une infrastructure plus récente, ce qui n'est pas prévu à court terme.",
      "nl": "Our internal mail server (Exchange 2019) does not support the technologies required to run MailCategory in a browser. This feature can only be considered if the infrastructure is migrated to a more recent platform, which is not planned in the short term."
    }
  },
  {
    "id": "feat-newoutlook",
    "category": "Compatibilité",
    "status": "WontImplement",
    "stakeholderValidationRequired": false,
    "plannedDate": null,
    "targetDate": null,
    "completedDate": null,
    "title": {
      "fr": "Support du nouvel Outlook pour Windows",
      "nl": "New Outlook for Windows support"
    },
    "description": {
      "fr": "Rendre le module compatible avec le nouvel Outlook pour Windows, progressivement proposé par Microsoft comme remplacement d'Outlook classique.",
      "nl": "Make the add-in compatible with the new Outlook for Windows, gradually offered by Microsoft as a replacement for classic Outlook."
    },
    "rationale": {
      "fr": "Depuis début 2026, Microsoft a confirmé que le nouvel Outlook pour Windows ne supporte pas les comptes Exchange on-premise comme le nôtre. Tant que notre infrastructure reste sur Exchange 2019 interne, le nouvel Outlook ne peut pas être utilisé dans notre environnement.",
      "nl": "Since early 2026, Microsoft has confirmed that the new Outlook for Windows does not support on-premise Exchange accounts like ours. As long as our infrastructure remains on internal Exchange 2019, the new Outlook cannot be used in our environment."
    }
  }
]

```
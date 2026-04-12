```json
[
  {
    "version": "1.1.0",
    "releaseDate": "2026-04-12",
    "type": "Website",
    "highlights": [
      {
        "fr": "Refonte du site : recherche FAQ, demandes de fonctionnalités, votes et roadmap visuelle",
        "nl": "Website overhaul: FAQ search, feature requests, voting and visual roadmap"
      }
    ],
    "added": [
      {
        "fr": "Recherche en temps réel sur la page FAQ avec mise en évidence des mots-clés dans les questions et réponses",
        "nl": "Real-time search on the FAQ page with keyword highlighting in questions and answers"
      },
      {
        "fr": "Page Demandes de fonctionnalités : soumettez vos idées et votez pour les fonctionnalités qui vous tiennent à cœur",
        "nl": "Feature Requests page: submit your ideas and vote for the features that matter most to you"
      },
      {
        "fr": "Système de vote communautaire avec déduplication par nom d'utilisateur",
        "nl": "Community voting system with username-based deduplication"
      },
      {
        "fr": "Roadmap visuelle repensée : frise chronologique verticale avec détails par élément et affichage des dates",
        "nl": "Redesigned visual roadmap: vertical timeline with per-item details and date display"
      },
      {
        "fr": "Page Notes de version complète avec historique du site et du module complémentaire",
        "nl": "Full Release Notes page with history of the website and the add-in"
      },
      {
        "fr": "Drapeaux de fonctionnalités : les administrateurs peuvent activer ou désactiver des sections (roadmap, demandes, votes) via le fichier de configuration sans redémarrage",
        "nl": "Feature flags: administrators can enable or disable sections (roadmap, requests, voting) via the configuration file without restarting"
      },
      {
        "fr": "Tout le contenu du site (FAQ, roadmap, notes de version, demandes) est désormais stocké en base de données",
        "nl": "All website content (FAQ, roadmap, release notes, requests) is now stored in a database"
      }
    ],
    "fixed": [],
    "changed": [
      {
        "fr": "La roadmap et les demandes de fonctionnalités sont maintenant deux pages distinctes avec des objectifs clairs",
        "nl": "The roadmap and feature requests are now two separate pages with clear purposes"
      },
      {
        "fr": "Le filtre de la FAQ est désormais traité côté serveur pour de meilleures performances",
        "nl": "The FAQ filter is now handled server-side for better performance"
      }
    ],
    "knownLimitations": [
      {
        "fr": "Les demandes soumises nécessitent une validation par un administrateur avant d'apparaître dans la liste publique",
        "nl": "Submitted requests require administrator approval before appearing in the public list"
      },
      {
        "fr": "La base de données est SQLite par défaut ; une migration vers PostgreSQL est prévue dans une version future",
        "nl": "The database uses SQLite by default; a migration to PostgreSQL is planned for a future version"
      }
    ]
  },
  {
    "version": "1.0.0",
    "releaseDate": "2026-04-01",
    "type": "Website",
    "highlights": [
      {
        "fr": "Lancement du site d'information MailCategory",
        "nl": "Launch of the MailCategory information website"
      }
    ],
    "added": [
      {
        "fr": "Page d'accueil avec présentation du module et guide de démarrage rapide",
        "nl": "Home page with add-in overview and quick start guide"
      },
      {
        "fr": "Guide d'installation pas à pas",
        "nl": "Step-by-step installation guide"
      },
      {
        "fr": "Page d'information sur les contraintes webmail (OWA)",
        "nl": "Webmail (OWA) constraint information page"
      },
      {
        "fr": "Page de contexte technique (Pourquoi Outlook Desktop ?)",
        "nl": "Technical context page (Why Outlook Desktop?)"
      },
      {
        "fr": "Support bilingue français / anglais",
        "nl": "Bilingual French / English support"
      }
    ],
    "fixed": [],
    "changed": [],
    "knownLimitations": [
      {
        "fr": "Le contenu FAQ est statique (géré via fichiers JSON)",
        "nl": "FAQ content is static (managed via JSON files)"
      }
    ]
  },
  {
    "version": "1.0.0",
    "releaseDate": "2026-04-01",
    "type": "Addin",
    "highlights": [
      {
        "fr": "Première version officielle du module MailCategory pour Outlook",
        "nl": "First official release of the MailCategory add-in for Outlook"
      }
    ],
    "added": [
      {
        "fr": "Panneau de catégorisation intégré dans le ruban Outlook",
        "nl": "Categorisation panel integrated in the Outlook ribbon"
      },
      {
        "fr": "Application de catégories sur les e-mails sélectionnés",
        "nl": "Apply categories to selected emails"
      },
      {
        "fr": "Chargement dynamique des catégories disponibles depuis le serveur Exchange",
        "nl": "Dynamic loading of available categories from the Exchange server"
      },
      {
        "fr": "Compatible avec Outlook Desktop (version classique) sur Exchange 2019 on-premise",
        "nl": "Compatible with Outlook Desktop (classic version) on Exchange 2019 on-premise"
      }
    ],
    "fixed": [],
    "changed": [],
    "knownLimitations": [
      {
        "fr": "Non compatible avec OWA, le nouvel Outlook, ou Exchange Online",
        "nl": "Not compatible with OWA, the new Outlook, or Exchange Online"
      },
      {
        "fr": "Nécessite Windows et Outlook Desktop (version classique)",
        "nl": "Requires Windows and Outlook Desktop (classic version)"
      }
    ]
  }
]


```
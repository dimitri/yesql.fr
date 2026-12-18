+++
title   = "Membres"
type    = "members"
slug    = "membres"
weight  = 30
nav     = "Membres"
description = "Maintenance amont de pgloader, pgcopydb, pg_auto_failover et pgextwlist : correctifs priorisés, influence sur la feuille de route, et un rapport trimestriel public."
kicker  = "Maintenance open source, co-financée, par l'auteur"
summary = "Financer ensemble la maintenance des outils dont vos productions dépendent : un investissement dans la stabilité de votre propre infrastructure. Un premier regard sur vos tickets sous une semaine, un mot à dire sur la feuille de route, un accès à l'auteur par GitHub ou e-mail, et un rapport trimestriel public."

# Intertitres des deux groupes de cartes, et la note qui les suit.
[groups]
  membership = "Adhésion à la maintenance"
  fund       = "Financer un chantier précis"
  note       = "Open source, au mieux, avec toute mon attention : votre adhésion paie les factures, donc mes journées de travail vont à ces outils plutôt qu'à d'autres missions pour rester à flot. Le code reste libre d'usage, à 0 €. Ce que vous achetez : un regard plus précoce sur vos tickets, un mot à dire sur la feuille de route, et des outils qui continuent d'être maintenus. Les versions visent un rythme trimestriel ; c'est le financement qui permet à chaque cycle d'exister. La facturation annuelle coûte autant que la mensuelle, et les bons de commande sont acceptés."

# Libellés des paliers récurrents, indexés par l'`id` de data/members.toml.
# Aucun montant ici : les prix sont dans le fichier de données, une seule fois.
[tier_labels]
  [tier_labels.community]
    name = "Communauté"
    lede = "Pour évaluer, ou pour un usage non critique."
    what = "Open source, au mieux, via GitHub, comme pour tout le monde."
  [tier_labels.supporter]
    name = "Soutien"
    lede = "Vous aidez à maintenir ces outils, et on le sait."
    what = "Cité dans le rapport trimestriel (avec votre accord), et un vote non contraignant sur les priorités de la feuille de route. Vos tickets sont traités avec la file publique."
  [tier_labels.professional]
    name = "Professionnel"
    lede = "Quand une production dépend de l'outil."
    what = "Un regard plus précoce sur vos tickets : une première évaluation écrite sous 5 jours ouvrés (objectif). Les correctifs reproductibles sont planifiés dans un cycle de version, dans l'ordre de réception."
  [tier_labels.sponsor]
    name = "Sponsor"
    lede = "Quand votre feuille de route dépend de la sienne."
    what = "Tout ce qu'inclut Professionnel, plus une influence sur la feuille de route et du temps consacré, à chaque cycle, à ce dont vous avez le plus besoin."

# Achats ponctuels.
[oneoff_labels]
  [oneoff_labels."per-release"]
    name = "Sponsor de version"
    unit = "par version"
    what = "Vos correctifs et vos fonctionnalités priorisés dans une version donnée, et votre nom dans les notes de version."
    note = "Un seul sponsor par version."
  [oneoff_labels."fast-lane"]
    name = "Correctif prioritaire"
    unit = "par ticket"
    lede = "Un bloquant urgent, traité en premier."
    what = "Placé en tête de la file financée et traité en premier, planifié pour la version suivante s'il est reproductible. Première évaluation écrite sous 5 jours ouvrés (objectif). Aucun abonnement requis."

# Le bénéfice propre aux membres, celui qui n'existe pas sur la boutique.
[newsletter]
  title = "La lettre trimestrielle"
  archive_label = "Lire les rapports publics"
  archive_href  = "https://oss.theartofpostgresql.com/letters/"
  lede  = "Quatre fois par an, ce qui a bougé — dans The Art of PostgreSQL et dans les projets que je maintiens. Pas de reprise du blog, pas de promotion."
  bullets = [
    "Ce qui est nouveau dans The Art of PostgreSQL : chapitres, ateliers, contenus",
    "Ce qui a été livré dans pgloader, pgcopydb, pg_auto_failover et pgextwlist",
    "Ce sur quoi je travaille ensuite, et pourquoi",
    "L'état des campagnes de financement en cours",
  ]
  note = "Quatre envois par an. Désinscription en un clic."

# Un renvoi vers la page dédiée au financement à seuil — pas un second
# argumentaire ici. L'adhésion finance la maintenance au quotidien ; une
# campagne finance une fonctionnalité nommée, un engagement différent avec
# sa propre page.
[campaign_teaser]
  note = "Vous préférez financer une fonctionnalité précise plutôt qu'un abonnement ?"
  cta  = "Voir la campagne en cours"
  href = "/fr/campaigns/"
# Achats par un service procurement. La grille ci-dessus envoie chaque
# acheteur vers un paiement par carte chez ThriveCart — ce que la politique
# interne d'un grand groupe interdit justement. Ce bloc est l'autre porte ;
# il existe parce qu'un acheteur réel a écrit sans pouvoir utiliser la
# première.
[procurement]
  title = "Vous passez par un service achats ?"
  note  = "Chaque niveau est disponible sur facture : à l'année ou au mois, par virement, avec votre numéro de bon de commande sur la facture. YeSQL est une SAS française — immatriculation, numéro de TVA et coordonnées bancaires figurent sur les mentions légales, et les formalités de référencement fournisseur ne posent aucun problème."
  cta   = "Demander une facture"
  link_label = "mentions légales"
  link_href  = "/fr/mentions-legales/"
+++

Les outils que je maintiens tournent en production chez des gens que je ne
connais pas, et c'est très bien ainsi. Les maintenir est un travail de chaque semaine : reproduire les signalements, relire les
contributions, suivre chaque nouvelle version de PostgreSQL, publier les
correctifs pour tout le monde. Devenir membre, c'est financer ce travail avec
les autres entreprises qui utilisent ces outils, et avoir son mot à dire sur la
façon dont il se déroule.

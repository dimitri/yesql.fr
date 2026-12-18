+++
title   = "Members"
type    = "members"
slug    = "members"
weight  = 30
nav     = "Members"
description = "Upstream maintenance for pgloader, pgcopydb, pg_auto_failover and pgextwlist: prioritized fixes, roadmap influence, and a public quarterly report."
kicker  = "Open source maintenance, co-funded, from the author"
summary = "Fund the maintenance of the tools your production depends on, together: an investment in the stability of your own infrastructure. A first look at your issues within a week, a say in the roadmap, access to the author by GitHub or email, and a public quarterly report."

# Headings of the two card groups, and the note under them.
[groups]
  membership = "Maintenance membership"
  fund       = "Fund a specific piece of work"
  note       = "Open source, best effort, at full focus: your membership pays the bills, so my working days go to these tools instead of to other work to stay afloat. The code stays free to use at €0. What you buy is an earlier look at your issues, a say in the roadmap, and tools that keep being maintained. Releases target a quarterly cadence; funding is what makes each cycle happen. Annual invoicing costs the same as monthly, and purchase orders are accepted."

# Labels for the recurring tiers, keyed by the `id` in data/members.toml.
# No amount here: the prices live in the data file, exactly once.
[tier_labels]
  [tier_labels.community]
    name = "Community"
    lede = "For evaluating, or non-critical use."
    what = "Open source, best effort, through GitHub, like everyone else."
  [tier_labels.supporter]
    name = "Supporter"
    lede = "You keep these tools maintained, and you are counted."
    what = "Named in the quarterly report (with your permission), and a non-binding vote on roadmap priorities. Your issues are handled with the public queue."
  [tier_labels.professional]
    name = "Professional"
    lede = "When a production system depends on the tool."
    what = "An earlier look at your issues: a written first assessment within 5 business days (target). Reproducible fixes are scheduled into a release cycle, in the order received."
  [tier_labels.sponsor]
    name = "Sponsor"
    lede = "When your roadmap depends on its roadmap."
    what = "Everything in Professional, plus roadmap input and time set aside in each cycle for what you need most."

# One-off purchases.
[oneoff_labels]
  [oneoff_labels."per-release"]
    name = "Release sponsor"
    unit = "per release"
    what = "Your fixes and features prioritized in one given release, and your name in the release notes."
    note = "One sponsor per release."
  [oneoff_labels."fast-lane"]
    name = "Priority fix"
    unit = "per issue"
    lede = "One urgent blocker, put first."
    what = "Put at the top of the funded queue and worked on first, scheduled for the next release if it can be reproduced. First assessment within 5 business days (target). No subscription required."

# Membership's own benefit — the one the store does not sell.
[newsletter]
  title = "The quarterly letter"
  archive_label = "Read the public reports"
  archive_href  = "https://oss.theartofpostgresql.com/letters/"
  lede  = "Four times a year, what moved — in The Art of PostgreSQL and in the projects I maintain. Not a blog digest, not a promotion."
  bullets = [
    "What is new in The Art of PostgreSQL: chapters, workshops, material",
    "What shipped in pgloader, pgcopydb, pg_auto_failover and pgextwlist",
    "What I am working on next, and why",
    "Where the open funding campaigns stand",
  ]
  note = "Four sends a year. One-click unsubscribe."

# A pointer to the separate threshold-crowdfunding page — not a second
# pitch here. Membership funds day-to-day maintenance; a campaign funds one
# named feature, which is a different commitment with its own page.
[campaign_teaser]
  note = "Prefer backing one specific feature outright instead of a subscription?"
  cta  = "See the current campaign"
  href = "/en/campaigns/"
# Enterprise procurement. The tier grid above sends every buyer to a
# ThriveCart checkout that takes a card — which is precisely what a large
# company's policy forbids. This block is the other door, and it exists
# because a real buyer wrote in unable to use the first one.
[procurement]
  title = "Buying through procurement?"
  note  = "Every tier is available on invoice: annual or monthly, paid by bank transfer, with your purchase-order number on the invoice. YeSQL is a French SAS — registration, VAT number and bank details are on the legal notice, and supplier-onboarding paperwork is no trouble."
  cta   = "Ask for an invoice"
  link_label = "legal notice"
  link_href  = "/en/legal-notice/"
+++

The tools I maintain run in production for people I have never met, and that
is exactly as it should be. Keeping them
maintained is a weekly job: reproducing reports, reviewing contributions,
following each new PostgreSQL release, publishing fixes for everyone.
Becoming a member means funding that job together with the other companies
that run these tools, and having a part in how it goes.

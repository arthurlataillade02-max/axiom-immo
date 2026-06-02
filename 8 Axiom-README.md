# Axiom — Opportunités immobilières à fort potentiel

Site de détection et d'analyse d'opportunités immobilières sous-évaluées en France.

## Stack technique

- HTML / CSS / JS vanille (zéro dépendance)
- Hébergement : Vercel (statique)
- Auth future : Supabase
- Paiement futur : Stripe

## Structure du projet

```
axiom-project/
├── index.html        ← Site complet (HTML/CSS/JS)
├── favicon.svg       ← Favicon temporaire
├── site.webmanifest  ← PWA manifest
├── robots.txt        ← SEO crawling
├── sitemap.xml       ← SEO sitemap
├── vercel.json       ← Configuration Vercel
├── .gitignore
└── README.md
```

## Déploiement Vercel

URL de production : `https://axiom-immo.vercel.app`

## Intégrations prévues

- [ ] Stripe — paiement abonnements (19€/39€/79€/mois)
- [ ] Supabase — authentification membres + stockage fiches
- [ ] Mailchimp ou Brevo — newsletter + capture emails
- [ ] Agent IA — scraping Leboncoin/SeLoger automatique

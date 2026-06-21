# Maoba Marketing Digital

Site vitrine officiel de **Maoba Marketing Digital**, agence web pour les entreprises de Guinée (Boké & Conakry).

🌐 **Site en ligne** : [maoba-marketing-digital.netlify.app](https://maoba-marketing-digital.netlify.app)

## À propos

Site one-page conçu pour être envoyé directement sur WhatsApp à un prospect : il présente l'agence, ses services, ses tarifs, ses réalisations, sa méthode de travail, et un contact direct WhatsApp. Mobile-first, rapide à charger, sans framework.

## Sections

- **Accueil** — Hero avec photo animée (effet Ken Burns) et appel à l'action WhatsApp
- **À propos** — Présentation du fondateur, Amzo Diallo
- **Services** — Sites vitrines, restaurants/hôtels, artistes, référencement local, hébergement, maintenance
- **Tarifs** — 3 formules (Lancement, Business, Premium)
- **Réalisations** — Cartes cliquables vers les sites déjà livrés à des clients
- **Méthode** — Les 6 étapes de travail, de l'échange à la mise en ligne
- **FAQ** — Questions fréquentes en accordéon
- **Contact** — Bouton WhatsApp et coordonnées

## Stack technique

HTML / CSS / JavaScript vanilla — aucun framework, aucun build.

```
index.html      page unique avec toutes les sections
style.css       styles, couleurs, animations
script.js       menu mobile, scroll, FAQ, apparitions au scroll (Intersection Observer)
netlify.toml    configuration de déploiement Netlify
images/         photos et visuels du site
```

## Déploiement

Le site est statique : aucune étape de build n'est nécessaire. Il est déployé sur Netlify directement à partir de la racine du dépôt.

```bash
# Aperçu local
python3 -m http.server 8765
# puis ouvrir http://localhost:8765
```

## Contact

📱 WhatsApp : [+224 626 16 95 87](https://wa.me/224626169587)
✉️ maobamarketingdigital@gmail.com

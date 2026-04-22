# Plein Gaz Mécanique — Règles du projet

## Identité visuelle
- Esthétique **garage performance** : noir mat dominant, accents orange feu
- Couleur principale : `#ff5b1e` (orange feu)
- Fond : `#111111` ou `#0d0d0d` (noir mat)
- Texte : blanc cassé `#f0f0f0`, gris `#aaaaaa` pour le secondaire

## Typographie
- Titres : **Anton** (Google Fonts) — bold, tout en majuscules
- Corps : **Barlow** ou **Barlow Condensed** (Google Fonts)
- Pas de serif, pas de polices corporatives

## Ton et contenu
- Ton québécois : direct, chaleureux, pas corporatif
- On tutoie le client
- Phrases courtes, vocabulaire de garage
- Spécialités : VTT, motoneige, moto (Trois-Rivières)

## Animations
- GSAP installé dans `node_modules/gsap`
- Animations au scroll (ScrollTrigger) sur toutes les sections
- Entrées : fade-up, slide-in, stagger sur les listes
- Pas d'animations trop complexes sur mobile — garder fluide

## Développement
- **Mobile-first toujours** — penser petit écran avant grand écran
- Images dans `/images/` — à optimiser (WebP) avant déploiement
- Pas de framework JS lourd — HTML/CSS/GSAP vanilla
- Déploiement cible : **Vercel**

## Structure des fichiers
```
pleingaz/
├── index.html
├── images/
├── CLAUDE.md
├── README.md
├── vercel.json
├── package.json
└── node_modules/
```

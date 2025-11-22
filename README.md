# Les Merveilles au Levain - Site Web

Site web professionnel pour la boulangerie artisanale primée "Les Merveilles au Levain" à Remicourt, Belgique.

## 🥖 À Propos

Boulangerie artisanale spécialisée dans les pains au levain naturel, viennoiseries primées et glaces artisanales.

**Récompenses :**
- 🥇 Meilleur Artisan Boulanger Pâtissier Francophone 2025
- 🥇 Croissant d'Or 2023-2025
- ⭐ Finaliste Aspirant Baker 2008 & 2013

## 📁 Structure du Site

### Pages
- **index.html** - Page d'accueil complète
- **glaces.html** - Présentation des glaces artisanales avec tarifs
- **commander.html** - Page de commande des pains

### Fichiers techniques
- **style.css** - Styles personnalisés et animations
- **script.js** - Interactions JavaScript (menu mobile, formulaires, animations)
- **571569397_788647807274662_411503079654002575_n.jpg** - Logo de la boulangerie

### Dossier glaces/
Photos des glaces artisanales utilisées sur la page glaces.html

## 🎨 Design

- **Palette de couleurs** : Tons dorés (#b8914a) et beiges (#faf8f3) inspirés du logo
- **Typographie** : Playfair Display (serif élégant) + Inter (moderne)
- **Style** : Chaleureux, artisanal, haut de gamme
- **Framework CSS** : Tailwind CSS via CDN

## ✨ Fonctionnalités

### Navigation
- Header fixe avec navigation desktop
- Menu mobile slide-in responsive
- Active state sur scroll
- Smooth scroll avec offset pour header fixe

### Interactions
- Animations fade-in au scroll (IntersectionObserver)
- Bouton scroll-to-top
- Formulaires avec simulation d'envoi
- Transitions fluides et élégantes

### Pages principales

#### Page d'accueil (index.html)
- Hero avec récompense 2025 mise en avant
- Section récompenses
- À propos de Damian
- Présentation des 3 gammes de produits
- Explication des bénéfices du levain naturel
- Galerie photos
- Horaires et localisation
- Formulaire de contact

#### Page Glaces (glaces.html)
- Présentation des 4 saveurs :
  - Caramel Noisettes
  - Praliné Noix de Pécan
  - Spéculoos
  - Stracciatella
- Tarifs :
  - 250ml : 5€
  - 500ml : 8€
  - 1 Litre : 16€

#### Page Commander (commander.html)
- Disponibilité des pains par jour :
  - **Mercredi** : Petit Épeautre Bio, Gamins, Paysan, Rustique
  - **Jeudi** : Épeautre, Gamins, Paysan, Tourte Seigle, Rustique
  - **Vendredi** : Brioches, Cramique Craquelin, Épeautre, Gamins, Norvégien Bio, Paysan, Rustique
  - **Samedi** : Épeautre, Gamins, Khorasan Bio, Norvégien Bio, Paysan, Rustique, Sarrasin Bio
- Formulaire de commande avec date de retrait

## 📱 Coordonnées

- **Téléphone** : 019 30 42 47
- **Email** : contact@lesmerveillesaulevain.be
- **Adresse** : Rue Jules Mélotte 2, 4350 Remicourt, Belgique
- **Facebook** : [lesmerveillesaulevain](https://www.facebook.com/lesmerveillesaulevain)

### Horaires d'ouverture
- Mercredi : 08h00 - 17h00
- Jeudi : 08h00 - 17h00
- Vendredi : 08h00 - 17h00
- Samedi : 08h00 - 16h00

## 🚀 Utilisation

Aucune installation nécessaire ! Le site est 100% statique et fonctionne directement dans le navigateur.

1. Ouvrez `index.html` dans votre navigateur
2. Toutes les dépendances (Tailwind CSS, Google Fonts) sont chargées via CDN
3. Le site est entièrement fonctionnel localement

## 🔧 Personnalisation

### Modifier les couleurs
Les couleurs principales sont définies dans la configuration Tailwind dans chaque fichier HTML :
```javascript
colors: {
    primary: { ... }, // Tons dorés
    cream: { ... },   // Tons beiges
    dark: '#2d2520',  // Marron foncé
}
```

### Modifier les coordonnées
Recherchez et remplacez dans tous les fichiers HTML :
- Téléphone : `019304247` ou `019 30 42 47`
- Email : `contact@lesmerveillesaulevain.be`
- Adresse : `Rue Jules Mélotte 2, 4350 Remicourt`

## 📋 Technologies Utilisées

- HTML5
- Tailwind CSS 3 (via CDN)
- JavaScript Vanilla (ES6+)
- Google Fonts (Playfair Display, Inter)
- Images Pexels (pour illustrations génériques)
- Photos locales (logo, glaces)

## ✅ Optimisations

- Responsive design (mobile-first)
- Lazy loading des images
- Animations fluides et performantes
- Custom scrollbar aux couleurs de la marque
- SEO-friendly (meta descriptions, titles)
- Accessibility (ARIA labels, navigation au clavier)

## 📄 License

Site web créé pour Les Merveilles au Levain - Tous droits réservés © 2025

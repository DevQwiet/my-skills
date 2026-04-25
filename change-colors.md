---
description: Change la palette de couleurs complète du site QwietDev en une seule commande
example: /change-colors --primary "#2B2D42" --accent "#E5A910" --background "#F7F7F9"
tags: [design, colors, theme]
---

# Change Colors Skill

Ce skill permet de changer toute la palette de couleurs du site QwietDev en une seule commande.

## Usage

```bash
/change-colors --primary <hex> --accent <hex> --background <hex>
```

## Arguments

- `--primary` : Couleur principale (texte/éléments sombres) - ex: `#222222`
- `--accent` : Couleur d'accent (boutons, liens, highlights) - ex: `#C59B27`
- `--background` : Couleur de fond (arrière-plan principal) - ex: `#F7F7F9`

## Process

1. **Analyse des couleurs actuelles**
   - Lit `src/index.css` et `tailwind.config.js`
   - Identifie toutes les couleurs actuelles et leurs variations
   - Génère une map de remplacement complète

2. **Génération des variations**
   - Crée des variations light/dark de chaque couleur
   - Génère les valeurs RGBA avec différentes opacités (0.04, 0.08, 0.12, 0.25, 0.35, 0.5, 0.65, 0.82, 0.92)
   - Calcule les dégradés pour les boutons et composants

3. **Remplacement dans les fichiers**
   - `src/index.css` : remplace toutes les couleurs CSS
   - `tailwind.config.js` : met à jour la palette Tailwind
   - `src/**/*.{jsx,js}` : remplace les couleurs inline et rgba()
   
4. **Validation**
   - Lance `npm run build` pour vérifier qu'il n'y a pas d'erreurs
   - Met à jour la mémoire projet avec la nouvelle palette

5. **Rapport**
   - Affiche un récapitulatif des couleurs changées
   - Indique le nombre de fichiers modifiés
   - Confirme le build réussi

## Exemple

```bash
/change-colors --primary "#1A1A2E" --accent "#FF6B6B" --background "#FAFAFA"
```

Cette commande remplacera :
- Anthracite `#222222` par `#1A1A2E`
- Jaune moutarde `#C59B27` par `#FF6B6B`
- Gris clair `#F7F7F9` par `#FAFAFA`

## Palette actuelle (référence)

- **Primary (anthracite)** : `#222222`
  - Light : `#333333`
  - Dark : `#0A0A0A`
  - RGBA base : `rgba(34, 34, 34, X)`

- **Accent (mustard)** : `#C59B27`
  - Light : `#D4AE47`, `#E3C167`
  - Dark : `#B38923`, `#9A7420`
  - RGBA base : `rgba(197, 155, 39, X)`

- **Background (gray)** : `#F7F7F9`
  - Card : `#FFFFFF`
  - Dark variant : `#333333`
  - RGBA base : `rgba(247, 247, 249, X)`

## Notes

- Les couleurs sont remplacées partout : CSS, Tailwind, composants inline
- Le skill génère automatiquement les variations nécessaires
- Un backup n'est pas créé : commit tes changements avant de lancer le skill
- Le dev server doit être relancé après l'exécution (`npm run dev`)

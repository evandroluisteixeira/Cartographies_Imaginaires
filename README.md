# 🗺️ Cartographies Imaginaires  
## Génération de cartes abstraites avec Python et bruit de Perlin

“Cartographies Imaginaires” est une exploration visuelle fondée sur un principe simple :  
transformer un bruit cohérent en un territoire fictif.  
À partir d’une matrice de valeurs continues, nous créons des zones — mer, côte, terre, montagne —  
et composons une carte qui pourrait appartenir à un monde oublié, intérieur ou lointain.

Ce projet fait partie d’une série d’études en art génératif visant à construire un portfolio mêlant technique, esthétique et narration visuelle.

---

## 🎯 Objectifs du projet

- Générer un bruit cohérent (Perlin) en 2D  
- Normaliser et segmenter ce bruit en régions  
- Créer une carte abstraite mais cohérente  
- Explorer différentes palettes de couleurs  
- Produire une image forte, expressive et poétique  

---

## 🧰 Technologies utilisées

- **Python**  
- **Google Colab**  
- `numpy` — manipulation des matrices  
- `matplotlib` — visualisation  
- `noise` — génération du bruit de Perlin  

---

## 🧠 Concept

Le bruit de Perlin est un bruit “cohérent” :  
il génère des variations douces, continues, idéales pour simuler des phénomènes naturels.

En appliquant des seuils sur ce bruit, on peut créer :

- des mers profondes  
- des plages  
- des plaines  
- des plateaux  
- des montagnes  

Chaque carte est unique, mais toutes partagent une logique organique.

---

## 📄 Structure du projet

cartographies_imaginaires/
│
├── notebook.ipynb           # notebook complet
├── carte_terrain.png       # rendu principal (optionnel)
└── README.md                # ce fichier


---

## 🧩 Code principal (extrait)

```python
noise = generate_noise(width, height)
map_img = create_map(noise)

plt.figure(figsize=(8, 8))
plt.imshow(map_img, cmap="terrain")
plt.axis("off")
plt.show()

Projet créé par Evandro Teixeira, dans le cadre d’une exploration personnelle en art génératif, creative coding et narration visuelle.

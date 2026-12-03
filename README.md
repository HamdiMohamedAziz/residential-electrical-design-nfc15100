# ⚡ Conception d'une installation électrique résidentielle — Villa S+3

Projet personnel de conception complète d'une installation électrique basse tension pour une villa (S+3), réalisé selon la norme **NF C 15-100** : bilan de puissance, schéma unifilaire du tableau général et plans d'implantation (éclairage, prises et courants faibles).

> Projet réalisé à titre personnel dans le cadre d'une recherche d'emploi en ingénierie électrique.

---

## 📁 Contenu du projet

| Fichier | Description |
|---|---|
| [`Bilan_de_Puissance.xlsx`](Bilan_de_Puissance.xlsx) | Bilan de puissance installée et diversifiée (coefficients Ku / Ks), réserve de 20 % et dimensionnement du disjoncteur d'abonné |
| [`Schéma_unifilaire.pdf`](Schéma_unifilaire.pdf) | Schéma unifilaire du tableau général : différentiels, disjoncteurs divisionnaires, sections de câble |
| [`Plan-Eclairage.pdf`](Plan-Eclairage.pdf) | Plan d'implantation du circuit éclairage (spots, appliques, commandes, va-et-vient, télérupteur) |
| [`Plan-Prises.pdf`](Plan-Prises.pdf) | Plan d'implantation des prises de courant, circuits spécialisés et courants faibles (TV, RJ45) |
| [`Plan_Schéma.dwg`](Plan_Schéma.dwg) | Fichier source AutoCAD des plans et du schéma |

---

## 🧭 Méthodologie

1. **Recensement** des récepteurs par pièce et calcul de la puissance installée
2. **Application des coefficients** d'utilisation (Ku) et de simultanéité (Ks) pour obtenir la puissance diversifiée
3. **Dimensionnement** du disjoncteur d'abonné et des différentiels (calibre, sensibilité, type AC / A selon les récepteurs)
4. **Répartition des circuits** au tableau général, choix des sections de câble et des disjoncteurs
5. **Réalisation des plans** d'implantation (éclairage et prises) conformes aux règles de la NF C 15-100

---

## 📊 1. Bilan de puissance

Le bilan est détaillé dans [`Bilan_de_Puissance.xlsx`](Bilan_de_Puissance.xlsx). Pour chaque circuit : nombre d'appareils, puissance unitaire, puissance installée, Ku, puissance d'utilisation, Ks par circuit.

| Étape | Valeur |
|---|---|
| Somme des puissances d'utilisation des circuits (après Ku et Ks circuit) | **≈ 12 818 W** |
| Coefficient de simultanéité du tableau (Ks) | 0,6 |
| Puissance après Ks | ≈ 7 691 W |
| Réserve pour extensions futures | + 20 % |
| **Puissance totale retenue** | **≈ 9 229 W** |

Circuits pris en compte : 6 circuits de prises, 2 climatiseurs, 2 circuits de volets roulants, four, hotte, lave-linge, lave-vaisselle et éclairage (spots LED, appliques, tubes LED, luminaire multilampe, éclairage de sécurité, lustre).

Sur la base d'une alimentation monophasée 230 V, la puissance retenue conduit à un courant d'environ 40 A, d'où le choix d'un **disjoncteur d'abonné 45 A bipolaire**.

---

## 🔌 2. Schéma unifilaire

![Schéma unifilaire](images/schema-unifilaire.png)

- Arrivée depuis le réseau STEG par câble **2 × 10 mm²**, protégée par un disjoncteur **45 A 2P**
- Protection différentielle **30 mA** : interrupteurs différentiels **25 A type AC** (circuits éclairage / usages courants) et **40 A type A** (circuits à électronique de puissance)
- Circuits d'éclairage : **10 A** en **1,5 mm²** (C1E à C6E, télérupteur C-T)
- Circuits de prises, climatisation, four, lave-linge, lave-vaisselle : **20 A** en **2,5 mm²**
- Hotte, réfrigérateur : **16 A** en **2,5 mm²**
- Volets roulants : **16 A** en **1,5 mm²**

---

## 💡 3. Plan d'éclairage

![Plan d'éclairage](images/plan-eclairage.png)

- Spots LED, appliques murales, luminaire multilampe, tubes LED et éclairage de sécurité
- Commandes : interrupteurs simples, doubles, va-et-vient, boutons-poussoirs (télérupteur) et détecteur de présence, à **120 cm** du sol
- Repérage des circuits C1E à C6E et C-T vers le tableau général
- Nombre de conducteurs de 1,5 mm² indiqué sur chaque liaison

---

## 🔋 4. Plan des prises de courant et courants faibles

![Plan des prises](images/plan-prises.png)

- Prises 2P+T à **45 cm** du sol, prises étanches à **120 cm**
- Circuits spécialisés : four / hotte / lave-vaisselle (C-F), lave-linge, réfrigérateur, chauffe-eau (C-H), 2 climatiseurs
- Volets roulants (circuits C1VR et C2VR), commandes par boutons-poussoirs deux directions
- Courants faibles : prises TV et prises RJ45 (câble de données, circuits C1D à C3D)
- Compteur d'énergie, boîtes de dérivation et repérage des circuits C1P à C6P

---

## 📚 Normes et références

- **NF C 15-100** — Installations électriques à basse tension
- [Infographie NF C 15-100 grand public — Legrand](https://assets.legrand.com/editorial/legrandfr/normes/infographie-norme-nfc15100-grand-public.pdf) — synthèse pédagogique des principales exigences
- [Cours NF C 15-100 — Meleec, Schneider](http://siteelectrotechnique.free.fr/Documents%20TGE/cours%20Meleec_NORMES_NFC15-100_C.pdf) — détail des règles de dimensionnement et de mise en œuvre
- [Bibliothèque de symboles électriques NF C 15-100 (DWG) — CalculPro](https://calculpro.fr/outils/electricite/symboles-electriques-nfc-15-100-dwg) — symboles normalisés utilisés sur les plans

## 🛠️ Outils utilisés

- **AutoCAD** — plans d'implantation et schéma unifilaire
- **Excel** — bilan de puissance

## 📂 Structure du dépôt

```
.
├── README.md
├── Bilan_de_Puissance.xlsx
├── Schéma_unifilaire.pdf
├── Plan-Eclairage.pdf
├── Plan-Prises.pdf
├── Plan_Schéma.dwg
└── images/
    ├── schema-unifilaire.png
    ├── plan-eclairage.png
    └── plan-prises.png
```

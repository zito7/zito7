# Bonjour, vous pouvez m'appeler Lenz!

**Étudiant en génie aérospatial · Je code des outils de simulation et d'analyse de données en Python.**

> *EN — Aerospace engineering student building simulation and data-analysis tools in Python. Bilingual French / English, based in Québec.*

---

## 🚀 Projets

| Projet | Description | Stack | Statut |
|---|---|---|---|
| **[Simulateur de trajectoire de fusée](https://github.com/zito7/rocket-trajectory-sim)** | Fusée multi-étages sur Terre sphérique en rotation : atmosphère ISA, traînée C_D(Mach), séparation d'étages, virage gravitationnel. Validé contre des solutions analytiques et le V-2 historique. **[▶️ Démo](https://rocket-trajectory-sim-n2nvfyubs9hxvbgfjhysd7.streamlit.app/)** | NumPy · SciPy (`solve_ivp`) · Plotly · Streamlit | ✅ En ligne |
| **[Outil de mécanique orbitale](https://github.com/zito7/orbital-mechanics-tool)** | Suivi de satellites en temps réel (TLE CelesTrak, SGP4), passages au-dessus de Montréal, transferts de Hohmann et bi-elliptiques, coût en Δv selon le pas de tir. Validé contre Skyfield. **[▶️ Démo](https://orbital-mechanics-tool-5thqh2q8wqzzz3ajuciaem.streamlit.app/)** | `sgp4` · NumPy · SciPy · Plotly · Streamlit | ✅ En ligne |
| **[Simulateur de drone : PID vs LQR](https://github.com/zito7/drone-control-pid-lqr)** | Quadrirotor non linéaire, PID en cascade, LQR et LQI comparés sous vent et rafales, saturation des rotors, commande à 200 Hz, animation. Validé contre des solutions analytiques. **[▶️ Démo](https://drone-control-pid-lqr-bqu2n7ak5gog33yfndbhxn.streamlit.app/)** | NumPy · SciPy · Plotly · Streamlit | ✅ En ligne |
| **[Détection de fraude transactionnelle](https://github.com/zito7/fraud-detection-pipeline)** | Pipeline de bout en bout : variables sans fuite, gradient boosting + Isolation Forest, seuil choisi par les coûts (−97 %), explication de chaque alerte, dérive (PSI), API FastAPI dans Docker. **[▶️ Démo](https://fraud-detection-pipeline-auvpfh6digbhodbctdesqe.streamlit.app/)** | pandas · scikit-learn · FastAPI · Docker · Streamlit | ✅ En ligne |

Les trois premiers projets forment une suite : **trajectoire → orbite → contrôle**. Le quatrième montre l'autre versant : données, apprentissage automatique et mise en production.

## 🧰 Outils

**Langages :** Python  
**Calcul scientifique et données :** NumPy, SciPy, pandas, scikit-learn  
**Visualisation :** Matplotlib, Plotly, Streamlit  
**Ingénierie logicielle :** Git, pytest, GitHub Actions, Docker, FastAPI

## ✅ Ce que chaque projet contient

- Une structure propre (`src/`, `tests/`, `pyproject.toml`)
- Des tests `pytest` exécutés par GitHub Actions
- Un README avec capture ou GIF, les équations utilisées et les choix techniques expliqués
- Une démo en ligne (Streamlit Cloud ou Hugging Face Spaces)

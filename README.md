# Bonjour, vous pouvez m'appeler Lenz!

J'étudie en génie aérospatial et j'aime comprendre les choses en les simulant. Quand une équation m'intrigue, je finis presque toujours par écrire un petit programme pour voir ce qu'elle fait vraiment. Ces projets sont nés comme ça.

*I'm an aerospace engineering student in Québec. I build simulation and data tools in Python, and I'm comfortable working in French or English.*

## Mes projets

**[Simulateur de trajectoire de fusée](https://github.com/zito7/rocket-trajectory-sim)** · [démo](https://rocket-trajectory-sim-n2nvfyubs9hxvbgfjhysd7.streamlit.app/)\
Une fusée à plusieurs étages qui décolle d'une Terre ronde et en rotation, avec une vraie atmosphère et une traînée qui change avec le Mach. Pour savoir si mes résultats tenaient la route, je les ai comparés au V-2 de 1944 : la portée et l'apogée tombent dans les valeurs publiées.

**[Outil de mécanique orbitale](https://github.com/zito7/orbital-mechanics-tool)** · [démo](https://orbital-mechanics-tool-5thqh2q8wqzzz3ajuciaem.streamlit.app/)\
Où est l'ISS en ce moment, et quand passera-t-elle au-dessus de Montréal? L'outil répond à ces questions à partir des données de CelesTrak, et il calcule aussi des transferts d'orbite. C'est en comparant mes calculs à Skyfield que j'ai trouvé un bug de 24° dans mes prédictions de passage.

**[Drone : PID contre LQR](https://github.com/zito7/drone-control-pid-lqr)** · [démo](https://drone-control-pid-lqr-bqu2n7ak5gog33yfndbhxn.streamlit.app/)\
Trois façons de stabiliser un drone dans le vent, qu'on regarde voler côte à côte. Le LQR est le plus rapide, mais sans action intégrale il ne compense jamais un vent constant. Le voir à l'écran m'a plus appris que mes notes de cours.

**[Détection de fraude](https://github.com/zito7/fraud-detection-pipeline)** · [démo](https://fraud-detection-pipeline-auvpfh6digbhodbctdesqe.streamlit.app/)\
J'ai voulu sortir de la physique. Ce projet suit une transaction de bout en bout : les variables, le modèle, le seuil de blocage fixé selon ce que coûte chaque erreur, l'explication de l'alerte, puis une API qui roule dans Docker.

Les trois premiers vont ensemble : une fusée monte, elle se met en orbite, puis il faut contrôler un engin. Le dernier montre ce que je sais faire du côté des données.

## Avec quoi je travaille

Python au quotidien : NumPy, SciPy, pandas, scikit-learn, Matplotlib, Plotly et Streamlit.\
Pour que ça reste propre : Git, pytest, GitHub Actions, Docker et FastAPI.

Chaque projet a ses tests, une démo en ligne et un README qui explique les équations et les choix que j'ai faits, y compris ce qui n'a pas marché du premier coup.

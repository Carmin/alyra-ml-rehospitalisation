# CardioVigie : risque de réhospitalisation après une insuffisance cardiaque

À la sortie d'une hospitalisation pour insuffisance cardiaque, le modèle estime pour chaque patient le risque d'être réhospitalisé ou de décéder dans les 90 jours. L'équipe rappelle les 20 % de patients les plus à risque, pour leur programmer un suivi rapproché.

> **Prototype de formation, pas un dispositif médical.**

Cas pratique de machine learning du bloc 3 de la certification RNCP 38616 (Alyra).

## Le notebook

[`cas_pratique_ml.ipynb`](cas_pratique_ml.ipynb), exécuté, en 12 chapitres : contexte, données, les 19 features, méthode d'évaluation, préparation, régression logistique, Random Forest, XGBoost, comparaison et choix, explication, évaluation finale sur le test set, limites.

## Les données

Jeu « Zigong » (hôpital de Zigong, Chine, 2016-2019), sur PhysioNet, en accès restreint : les données ne sont pas dans ce dépôt, et le notebook n'affiche que des agrégats (les effectifs de moins de 10 patients sont masqués). 1 994 patients, dont 557 avec l'événement (27,9 %).

## En bref

- Classification binaire supervisée ; 19 features choisies dans la littérature, toutes connues à la sortie.
- Trois modèles comparés en validation croisée (5 plis, répétés 5 fois) au score médical LACE : AUC précision-rappel de 0,413 (régression logistique), 0,436 (Random Forest) et 0,438 (XGBoost), contre 0,336 pour LACE et 0,280 au hasard.
- Modèle retenu : la régression logistique. À performance proche, la plus simple et la plus lisible.
- Test set (399 patients, utilisé une seule fois) : AUC précision-rappel de 0,402 (IC 95 % : 0,331 à 0,496 ; hasard : 0,278), AUC ROC de 0,619 (0,634 à 6 mois dans la littérature, Chen 2023), score de Brier de 0,192.
- En rappelant 18 % des patients du test, près d'un appel sur deux est utile (45,8 %), contre 40,4 % avec LACE et 27,8 % au hasard.

## Outils

Python, pandas, NumPy, Matplotlib, scikit-learn, XGBoost.

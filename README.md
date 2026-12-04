Etudiant A:Kwembou Giovani IR
Etudiant B:Ngoh Eva RC
Résultats du modèle

Dataset : **5 574 messages** (86.6 % `ham`, 13.4 % `spam`), découpé en **4 459** messages d'entraînement (80 %) et **1 115** messages de test (20 %).

Modèle  Exactitude (`accuracy`) Précision (`spam`)  Rappel (`spam`)  F1-score (`spam`)  Matrice de confusion (`[ham, spam]`) |
|
Naive Bayes** *(retenu)* | 0.9874 | 0.9927 | 0.9128 | 0.9510 | `[[965, 1], [13, 136]]` |
Régression logistique** | 0.9830 | 0.9390 | 0.9330 | 0.9360 | `[[957, 9], [10, 139]]` |

Modèle retenu : `Naive Bayes` (meilleur F1-score sur la classe `spam` : **0.951**), avec seulement 1 faux positif (1 message normal classé spam sur 966) et 136 spams détectés sur 149

1. Un « modèle » qui répond toujours `ham` aurait quelle exactitude sur ce dataset ? Pourquoi l'exactitude seule est-elle donc trompeuse ?
- Il obtiendrait une exactitude de **86.6 %** (`966 / 1115` sur le jeu de test), car le dataset est fortement déséquilibré (86.6 % de `ham` contre seulement 13.4 % de `spam`).

2. Pour un filtre anti-arnaque, quelle erreur est la plus grave : un faux positif ou un faux négatif ? Quelle métrique faut-il surveiller en priorité ?
- Un faux négatif (FN)  est l'erreur la plus grave sur le plan sécurité, car l'utilisateur risque de cliquer sur un lien frauduleux ou de divulguer ses informations sensibles.
- Il faut donc surveiller en priorité le **rappel (`recall`)** sur la classe `spam` , tout en contrôlant le **F1-score** afin de garder une bonne précision et ne pas bloquer des SMS légitimes importants (faux positifs).
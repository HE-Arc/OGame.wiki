# Cahier des charges

## Galactic Empire (Nom provisoire)

_Jeu univers / conquête spaciale_

Lorsqu'un utilisateur crée un compte:

* Création d'un système solaire vierge, contenant entre 5 et 8 planètes
* Attribution d'une de ces planètes au joueur _(planète mère)_

### Planète

  * Planète a des ratios de ressources
  * Le ratio dépend du nombre de planètes dans le système solaire, de sa position dans le système
  * Possède un nombre de case, chaque case étant un emplacement pour accueillir un bâtiment
  * Une planète a un propriétaire
  * Une planète a une position par rapport au système solaire

### Ressources

  * Il existe 3 types de ressources
    * Energie
    * Métal
    * Monnaie Galactique
  * Permet d'effectuer une action (pour l'énergie), ou de construire des _bâtiments_ pour le métal
  * La monnaie, quant à elle, sert à effectuer des échanges entre les joueurs ou le système, ou à lancer des recherches scientifiques.

### Bâtiments

  * Usines:
    * Extraction de métal
    * Extraction d'énergie
    * Création de systèmes de défense
    * Création de systèmes d'attaque
    * Laboratoire de recherche (Recherche création attaque, défense, extraction)
  * Vaisseaux:
    * Quantité d'énergie maximale -> déplacement
    * Force de frappe
  * Système de défense:
    * Systèmes actifs:
      * Missiles, tourelles, etc. Ne dépensent pas d'énergie, mais font baisser les points d'attaque de l'attaquant
    * Systèmes passifs:
      * Boucliers: fournissent des points de défense en fonction de l'énergie disponible

### Déroulement d'une attaque

  * Soustraire les points d'attaque de l'attaquant en fonction des systèmes de défense actifs de la planète attaquée
  * Si les points d'attaque de l'attaquant sont supérieurs aux points de défense des systèmes passifs (en fonction de l'énergie disponible), l'attaquant remporte la planète.
    * Sinon, le vaisseau d'attaque est détruit, et l'attaque a échoué

### Marché

  * Vente et achat de biens matériels entre les joueurs
    * Prix fixé par le vendeur
  * Vente de bien matériels par le système:
    * Prix selon _cours actuel_, calculé par le système, de la ressource
      * Cours journalier (Nouveau cours selon cours précédent +/- valeur aléatoire)

   
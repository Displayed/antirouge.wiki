Welcome to the antirouge wiki!
# USAGE
`classement_par_couleur()`
Donne le pourcentage de rouge dans le drapeau de chaque pays, renvoie un dictionnaire
Attention le temps d'execution est ~=10 minutes

` get_colour_name(rgb_triplet, a = webcolors.CSS21_HEX_TO_NAMES.items()):`
Donne la couleur la plus proche du pixel  "rgb_triplet", par defaut le deuxieme argument est une liste de 16 couleurs

`get_country_proportion_of_country_red(countr = "", prin=1):`
Donne la proportion de rouge pour le countr concerne, si pas de countr specifie, renvoie tous les pays et leur proportion, attention tres long

`get_country_proportion_of_country_red(countr = "France")`
`France : 33,33333%`
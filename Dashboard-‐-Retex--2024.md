# Balise

- [eco] Les mêmes tabs apparaissent plusieurs en cas de redémarrage intempestif des robots, à reproduire en simu pour investigation.
- 

# Robot

- [gdo] Il manque de la répétabilité dans les menus, l'ordre étant parfois différent, c'est pas évident dans les moments de matchs. je sais que c'est lié à l'ordre d'arriver des menus mais ca reste pénible quand tu as 3 minutes sur la table et que tu cherches ton menu
  - [sda] Je peux les ranger dans l'ordre alphabétique (ascendant ou descendant), comme tu préfères, en gardant "Exit Menu" en premier bouton.
- [gdo] Certains menus devraient être en onglets, comme l'a fait remonter Paul, les actuators osef de voir la table, vaut mieux occuper toute la page.
  - [sda]: il faudrait que la socket me dise si le menu est en "fullscreen" ou pas. Ou alors, on prend le partie de faire le menu qui prend toute la place et on met la table dans un onglet :) 
- [gdo]j'aimerais voir un widget sur l'état de la batterie
  - [sda] Il faut que la socket m'envoie ça :p 
- [gdo]un onglet avec l'état des firmwares 
  - [sda] Il faut que la socket m'envoie ça :p 
- [gdo]des codes/messages d'erreur parlant
- [gdo] La gestion sur le dashboard des actuators comme dans le monitor serait bien, avec des cursors par exemple. pour le mécano c'est compliqué de régler les actionneurs avec le monitor. 
  - [sda] Il faut que la socket m'envoie ça :p 
- gdo Les boutons sont trop petits surtout pour mes gros doigts
- [gdo] les stratégies c'est tout petit à sélectionner la checkbox, idem pour les autres menus du genre.
- [gdo] plantage du dashboard:
  - sur mon PC dans le navigateur, je rentre dans un menu
  - je reboot le robot
  - je clique sur un des sous menu encore à l'écran, tout le dashboard est planté
    - [sda] J'implémente le correctif suivant : en cas de déconnection de la WebSocket, le dashboard essaie de se reconnecter et une modal d'erreur empêche l'utilisateur de continuer à utiliser le dashboard.
- [eco] Les modals du wizard prennent toutes la hauteur de l'écran et le bout send dépasse du bas de l'écran, mais s'il n'y a quasiment rien dans la modal.
- [eco] Il faut un moyen d'interrompre le wizard si on s'est trompé (sur PC on fait juste un refresh de la page pour enlever la modal mais on  ne peut pas sur le robot).
    - [sda] Corrigé, le bouton de refresh doit apparaître par dessus tout élement afin de pouvoir faire un refresh.
- [gdo] la croix de fermeture n'apparait sur aucune fenêtre
    - [sda] Si ce n'est pas un Wizard, une croix apparait sur la modal pour la fermer. A l'heure actuelle, cette croix apparait selon le contenu du titre de la modal (s'il contient "Wizard" ou pas dedans)
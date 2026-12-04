# Esphome_Fridge_display

# V 2.6
###################################
#changelog:
#  V 2.6 Linky : affiche la puissance active en W (teleinfo_conso_puiss_active) au lieu de la puissance apparente en VA (qui inclut la reactive).
#  V 2.5 Bargraph % batterie : arrondi au quart le plus proche, couleur unique (1 rouge, 2 jaunes, 3-4 vertes). Batterie lue sur le GX Victron (tension et SOC). Retrait des capteurs de tension bms1 / bms2.
#  V 2.4 Bargraphs : une seule fonction commune draw_bargraph + echelles en substitutions (decharge batterie 2400 W pour Multiplus II 48/3000, panneaux->batteries 1340 W, MsunPV 2800 W, maison 6000 W). NaN affiche "--" sur les valeurs Linky. weather_icon_map en static, printf securises, heure via strftime. Compile avec ESPHome 2026.11.1
#  V 2.3 On s'adapte au modif de conf passage en Full Victron
#  V 2.2 Ameliorations via capteur smartshunt (valeurs reeles non estimées) + ajout total_W_Charge bat (chargeur rtouteur + chargeur classique + mppts)
#  V 2.1 Correction affichage couleur info meteo et printf + autonomie batterie hh:mm (en fonction de la demande en W)
#  V 2.0 Modif augmentation puissance solaire + modif victrons  + Corrections
#  V 1.9 modifi pour affichage suite a incompatibilité Esphome 2025 + correction linky today 
#  V 1.8 Gestion lumi  
#  V 1.7 Meteo  
#  V 1.6 Creation de l'interface page 1
#  V 1.5 First Release
#  V 1.0 Tests (POC)

Afficheur LCD WT32-SC01b (not -PLUS)

![tempsnip](https://github.com/patmtp35/Esphome_Fridge_display/assets/6410695/31298e34-b76c-44b2-944a-e285efb9698e)


Just Another Display to figure out it was simple with HA to display sensor in a good way.

First of all I want to replace my MsunPv Companion to have a biger hour and more esay to maintain LCD 

Now i'm there Work is still in progress .

to do list :

- Dimable Light Screen => Ok Done with HA Automation
- Enable Touch Screen => finaly Not usefull for me as it was in top oh the fridge :)
- Night Page => not usefull for me 
- Graphs Page => not usefull for me


Inspirations: 
https://community.home-assistant.io/t/wt32-sc01-with-esphome/473531/6

Thanks to : 
- https://github.com/tejasitraj/esphome-tiny-display
- https://github.com/jhogendorn/esphome-wt32-sc01-display
- https://github.com/krunkel/wt32sc01-with-esphome
- https://github.com/techdregs/E-Paper-DashBoard
  


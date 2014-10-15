# Données sur les communes

Chaque espèce est évaluée et le résultat enregistré dans la base MongoDB 
à l'aide de bobs_espece->enregistre_liste_communes_presence().

Il y a deux collections, la première ou est stocké des informations sur le traitement _especes_presence_communes_status_ comporte des informations comme la date de lancement, la date de fin et le dernier numéro de citation traité et le numéro de version.

La seconde stocke les résultats _especes_presence_communes_data_ qui contient le résultat de bobs_espece->liste_communes_presentes_2() avec le numéro de version en plus.

bobs_espace_commune::index_nombre_especes_par_commune()

# Données sur les mailles



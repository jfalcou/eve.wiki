Choses à discuster (mettre la date et l'acronyme devant chaque nouvel item serait une bonne idée):
 - [ ] 29/01/19 JT. la multiplication nécessite la creation de constantes localement (genre type mask = Constant<type,0x00FF>();) et de Upgrade<T> 

 - [ ] 29/01/19 JT. BOOST_ASSERT_MSG est remplacé par quoi ?

 - [ ] 29/01/19 JT. écrire les operateurs logical nécessite mask2logical et genmask et eux-même des comparateurs comme is_nez. Dans quel ordre fait-on tout ça ?

 - [ ] 29/01/19 JT. Quel mix de types pour bitwise_select simd ? De plus il y a une intrinsèque xop pour bitwise_select : on prend ou on laisse ?
 
 - [ ] 29/01/19 JT. Je croyais que requires n'était dispo qu'à partir d C++-20 et n'avait pas cette syntaxe ? D'où sort le requires utilisé ?
       
 - [ ] 29/01/19 JT. comment gère-t-on les alias (genre complement -> bitwise_not) ?

 - [ ] 28/01/19 JT. J'ai décidé de mettre les nouveaux trucs en haut de la page, plutôt qu'en bas : des contre-indications ?

 - [ ] 28/01/19 JT. pas de flags (genre -O3) pour la compil ?

 - [ ] 28/01/19 JT. EVE - the Expressixe Vector Engine : Joel corrige ça SVP ! La faute dans le titre (lol)
 
 - [ ] 28/01/19 JT.  Il faut faire la doc en // avec le code. Où la met-on ? Quel format utilise-t-on ?

 - [ ] 28/01/19 JT. Clang format ou autre chose, mais il faut un formatteur impartial...

 - [ ] Les quatre opérations sont add, sub, mul, div (div et mul encore à faire)

                                
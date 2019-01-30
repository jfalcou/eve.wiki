Choses à discuster (mettre la date et l'acronyme devant chaque nouvel item serait une bonne idée):

 - [ ] 29/01/19 JT. BOOST_ASSERT_MSG est remplacé par quoi ?
    - 30/01/19 JF static_assert

 - [ ] 29/01/19 JT. Quel mix de types pour bitwise_select simd ? De plus il y a une intrinsèque xop pour bitwise_select : on prend ou on laisse ?
    - 30/01/19 JF On avait quoi avant ? XOP on garde oui
 
 - [ ] 29/01/19 JT. Je croyais que requires n'était dispo qu'à partir d C++-20 et n'avait pas cette syntaxe ? D'où sort le requires utilisé ?
     - 30/01/19 JF - C'est une emulation, c'est defini dans detail/meta.hpp
       
 - [ ] 29/01/19 JT. comment gère-t-on les alias (genre complement -> bitwise_not) ?
     - 30/01/19 JF - Les fonctions sont des objets, donc dans le fichier ou y a le namespace eve { EVE_MAKE_CALLABLE(truc_,truc); }
       Tu rajoutes dans le namespace  inline const auto bitwise_not = complement;

 - [ ] 28/01/19 JT. pas de flags (genre -O3) pour la compil ?
    - 30/01/19 JF cmake .. -DCMAKE_BUILD_TYPE=Release est la manière correct de faire ça

 - [ ] 28/01/19 JT.  Il faut faire la doc en // avec le code. Où la met-on ? Quel format utilise-t-on ?
     - 30/01/19 JF C'es du sphinx, donc on fait à la main dans du .md au format markdown. Il faut 
     qu'on reprenne un maximum du foramt visuel de l'ancienne. Faut que je fasse un exemple dans doc/ 
     pour repartir de la.

 - [ ] 28/01/19 JT. Clang format ou autre chose, mais il faut un formatteur impartial...

 - [ ] Les quatre opérations sont add, sub, mul, div (div et mul encore à faire)

                                
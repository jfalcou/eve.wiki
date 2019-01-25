Choses à discuster :

 - [ ] Les quatre opérations sont add, sub, mul, div (TODO)

 - [ ] Les constantes -> complement (~) nécessite Allbits (function ordinaire à 0 paramètre non template ?) ?
     - les constantes seront mises en place lorsque les fonctions en aurotn besoins. Il faut en remettre le moins possible et utilisés au mieux le constructeur de wide. Allbits fait partie des trucs de bases qu'on va remettre
     -- crée-t-on un constant/ au même niveau que function/ ? aura-t-il des sous-genres scalar/, simd/, general/ ?

 - [ ] Quand faut-il déclarer nos fonctions constexpr ? 
   - des qu'elles sont évidemment constexpr. Idem pour noexcept

 - [ ] Les intrinsèques sont-elles constexpr ou le seront-elles à terme ?
    - non, ce sont des fonctions extern "C" elles ne seront jamais constexpr. C'est pour ça que wide n'a aucun membre constexpr.
    -- cela implique-t-il que les constantes simd ne seront pas constexpr ?

 - [ ] Pour une fonction comme bitwise_andnot qui s'écrit bitwise_and(a,complement(b)), doit-il y avoir des spécialisations scalaires et simd (si oui lesquelles) ou un bête catch all qui en ferait peut-être trop (et qui serait écrit où ?) ? 
   - on va démarrer avec un catch all et on avisera. Quant à son emplacement physique, je pense que avoir un general/ au meme niveau que scalar/ et simd/ est envisageable
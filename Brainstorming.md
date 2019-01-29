Choses à discuster (mettre la date et l'acronyme devant chaque nouvel item serait une bonne idée):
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

 - [X] Les constantes -> complement (~) nécessite Allbits (function ordinaire à 0 paramètre non template ?) ?
     - 24/01/19 J. les constantes seront mises en place lorsque les fonctions en aurotn besoins. Il faut en remettre le moins possible et utilisés au mieux le constructeur de wide. Allbits fait partie des trucs de bases qu'on va remettre
     - 25/01/19 JT. crée-t-on un constant/ au même niveau que function/ ? aura-t-il des sous-genres scalar/, simd/, general/ ?

 - [X] Quand faut-il déclarer nos fonctions constexpr ? 
   - 24/01/19 J. dès qu'elles sont évidemment constexpr. Idem pour noexcept

 - [X] Les intrinsèques sont-elles constexpr ou le seront-elles à terme ?
    - 24/01/19 J. non, ce sont des fonctions extern "C" elles ne seront jamais constexpr. C'est pour ça que wide n'a aucun membre constexpr.
    - 25/01/19 JT. cela implique-t-il que les constantes simd ne seront pas constexpr ? Comment faut-il les écrire ?

 - [X] Pour une fonction comme bitwise_andnot qui s'écrit bitwise_and(a,complement(b)), doit-il y avoir des spécialisations scalaires et simd (si oui lesquelles) ou un bête catch all qui en ferait peut-être trop (et qui serait écrit où ?) ? 
   - 24/01/19 J. on va démarrer avec un catch all et on avisera. Quant à son emplacement physique, je pense que avoir un general/ au meme niveau que scalar/ et simd/ est envisageable
   - 25/01/19 JT. Ok, mais en fait bitwise_andnot est un mauvais exemple (il y a des intrinsèques)

 - [X] 25/01/19 JT. bitwise_and (par exemple et puisque déjà écrit) a une intrinsèque sse1. Rajoute-t-on sse1 où se contente-t-on du découpage sse2/avx/avx2 ? 
      - 26/01/19 pas d'avx1 car trop marginal

 - [X] 25/01/19 JT.  Il me semble que 

              if constexpr( std::is_integral_v<T>     ) return _mm256_and_si256(v0,v1);

      est erroné en avx et ne marche qu'en avx2.
  
      Il faudrait :
 
         if constexpr( std::is_integral_v<T> ) return _mm256_castps_si256
                                    (_mm256_and_ps( _mm256_castsi256_ps(v0)
                                                 , _mm256_castsi256_ps(v1)
                                                 )
                                    );

      et mettre l'autre en avx2, mais s'il est déjà là à cause de  EVE_SUPPORTS(avx_) ça va couiner...
      Comment dit-on c'est pour avx mais pas pour avx2 ?
                                
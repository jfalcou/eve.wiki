Choses à discuster :

 - [ ] Les quatre opérations sont add, sub, mul, div (TODO)
 - [ ] Les constantes -> complement (~) nécessite Allbits (function ordinaire à 0 paramètre non template ?) ?
 - [ ] Quand faut-il déclarer nos fonctions constexpr ? 
 - [ ] Les intrinsèques sont-elles constexpr ou le seront-elles à terme ?
 - [ ] Pour une fonction comme bitwise_andnot qui s'écrit bitwise_and(a,complement(b)), doit-il y avoir des spécialisations scalaires et simd (si oui lesquelles) ou un bête catch all qui en ferait peut-être trop (et qui serait écrit où ?) ? 
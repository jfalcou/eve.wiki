Choses à discuster (mettre la date et l'acronyme devant chaque nouvel item serait une bonne idée):
 - [ ] 10/02/19 JT. Je me demande si extract et insert ne pourraient pas être étendus vu qu'on
        les conserve. On en aura besoin tôt pour les assert_good_shift.

      - genre extract(v0, v1) où v0 est un wide<A, N> , v1 un wide<I, M> ensemble d'indices 
       et le résultat serait un wide<A, M> contenant les choses extraites du premier 
       paramètre aux endroits définis par le second ?

      - Pour insert ce serait évidemment l'inverse on prend les élément du second paramètre
       pour les mettre dans le premier aux emplacements définis par le troisième

      - enfin y-a-t-il des possibilités nouvelles pour z=w[i] pour l'extracion et w[i]=z pour l'insertion ?  
        z et i partageant le même cardinal

 - [ ] 10/02/19 JT.  Au fait comment se comportent les wide<T,1> avec les scalaires ?
      - c'ets un type a part, rien de plus que avant.

 - [ ] 29/01/19 JT. Quel mix de types pour bitwise_select simd ? De plus il y a une intrinsèque xop pour bitwise_select : on prend ou on laisse ?
    - 30/01/19 JF On avait quoi avant ? XOP on garde oui


 - [ ] Les quatre opérations sont add, sub, mul, div (div et mul encore à faire)

                                
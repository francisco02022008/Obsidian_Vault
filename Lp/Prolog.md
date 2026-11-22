swipl(no terminal, na pasta do ficheiro) -> para dar run no prolog
["nome do ficheiro"] - para inicializar o ficheiro prolog

---
 predicado de unificação "=" -> dá o valor exato á variável, ou seja, "unifica" (ex: X = 21 + 1 vai devolver X= 21 +1, e se fizer posteriormente, Y = 2 + X isto vai devolver Y = 2 + 21 +1)
 
contrario -> \ =

---
operador de comparação " == " -> testa se as variáveis são exatamente a mesma coisa (ex: 4 == 4 é true,  2+1 == 3 é false,    X = 4, Y = X, X == Y é true e vai devolver as unificações X=4 e Y=X ) (como se fossem strings).

contrario -> \ ==
___
igualdade aritmética "=:=" -> faz avaliação numérica e compara (ex:X=3, X =:= 2+1 retorna True), (também n importa qual vem antes ou dps).

contrario -> = \ =
___
predicado pré-definido "is" -> unifica e faz avaliação numérica automaticamente (ex: X is 4 + 1, X == 5 retorna True)
___
"," -> conjunção (ex: A = 3, B = 5 é o mesmo que A = 3 e B = 5)
___
";" -> disjunção (ex: A = 3; A = 5 é o mesmo que A = 3 ou A = 5)
___
":-" -> consequência (A=3:- B=4 é o mesmo que A=3 se B=4)
___
==🟠write==("a") -> imprime "a" (ex: write(a),write(b) vai retornar ab)
___
==🟠writeln==("a") -> vai imprimir a e garantir q o proximo write é feito uma linha a baixo
___
==🟠read==("X") -> lê o input do utilizador e unifica-o à variável
____
?
![[Pasted image 20261119101619.png]]
?
___
ciclo forloop básico -> ==🟠forloop(Cont, N) :- Cont =< N, writeln(Cont), Cont_mais_um is Cont + 1, forloop(Cont_mais_um, N).==
___
LISTAS:
ex: [1, 3, ... , 7] ou [ola, 2, 3, sim]
Estas podem ser divididas:
ex: [Cabeça | Cauda] = [ola, sim, nao]
     vai devolver Cabeça = ola, Cauda = [sim, nao]
     (Cauda unifica sempre em forma de lista)
ex:[E1, E2 | Cauda] = [ola, sim, nao]
     vai devolver E1=ola, E2=sim, Cauda = [nao]
 ex:[paula | Cauda] = [paulo, sim, nao]
     vai devolver Cauda = [sim, nao]
ex: [hf | Cauda] = [ca, ola]
 devolve False pq "hf" não é variavel e nao dá para unificar com "ca"


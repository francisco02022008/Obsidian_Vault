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
 ___
paresLista([Lista], [Pos]) :-
	==🟠forall==(member(P, Pos), (==🟠nth1==(P, Lista, N).
-> sinônimo de "para cada P em Pos, dá a N o valor correspondente ao índice P da Lista"
ou seja
->forall percorre cada elemento de uma lista 
->nth1 atribui o valor da variável da Lista com índice P a N (todas as variáveis do exemplo podem ter outros nomes). 
___
A = [rock, metal, rock].
==🟠sort==(A, B).
B = [metal, rock]
->sort ordena(Crescente) e elimina os elementos repetidos de A e cria uma nova lista B com eles

A=[1, 2 ,3]
==🟠sort==(==🟠0==, @>=, A, B)
B= [3, 2 ,1]
-> com o sort assim, ele vai criar a lista nova mas com ordem contraria (decrescente)
___
A = [rock, metal, rock].
length(A, B). 
B = 3
-> ==🟠length== conta a quantidade de elementos que A tem e unifica esse valor a B
___
track(t_1, musicaA, [artistaA], albumA, rock, 50).
==🟠findall==(Genero, track( _, _, _, _, Genero, _), Generos)
-> o findal vai prcurar o valor da variavel definida em track, vau unificar Genero a esse valor e adicionar genero á lista Generos
___
==🟠member==(ana, [rui, ana]).
devolve True
-> member(a, [b]) verifica se a é um dos elementos da lista b
ou
?- ==🟠member==(N, [a, b, c]).
N = a ;
N = b ;
N = c.
-> percorre a lista toda e unifica a variavel a cada elemento.
___
cubo(X, Y) :- Y is X * X * X.
?- ==🟠maplist==(cubo, [1, 2, 3], L).  
->maplist aplica dá o valor de cada elemento da lista á primeira variável da função e retorna uma lista nova (L) com cada resposta, se tiver uma segunda lista, os elementos desta vão ser atribuídos á segunda variável e assim por diante.
(o numero de listas ou constantes tem q ser igual ao numero de variáveis da função -1, para deixar uma variável livre, e esta deve estar definida/unificada)

multiplica(Factor, X, Y, Z) :- Z is X * Y * Factor.
?- maplist(multiplica(10), [1, 2, 3], [1, 2, 3], L).
L = [10, 40, 90].
___
?- ==🟠include==(integer, [a, 1, b, 2, c], L).
L = [1, 2].
-> include pega no que tiver na lista e seja da classe que está na primeira posição(integer, var, nonvar...) e adiciona á lista

**Entrada e saída**
- input("...") -> valor que o utilizador escrever
- print(...)-> vai "imprimir" um valor
- return ... -> vai retornar um valor para operações posteriores
- int(==🟠==...) -> ... passa a ser lido como inteiro
- str(...) -> passa a ser lido como string(palavra)
- float(...) -> ... passa a ser lido como fração
- print(f"...{...}") -> permite q o print imprima uma string com variáveis dentro {entre chavetas}
- max("a","b") -> vai devolver o maior valor entre "a" e "b" (isto é bom para estabelecer valor minimo, pomos o "a"  como um mínimo pretendido e só devolve "b" se este for maior)
- min("a","b") -> segue a msm logica, devolve o menor (serve para estabelecer valor máximo)
- len(...) -> vai devolver a quantidade de .... (se ... for uma lista/dict/tuple, esta vai devolver a quantidade de valores dentro destes, se for uma string ent vai devolver o nº de caracteres)
- "a"".sort() -> vai organizar "a" por ordem alfabética/crescente (bom para comparar)
- "a".sort(reverse=True) -> vai organizar ao contrario/decrescente
- sorted(...) -> vai devolver o valor como uma copia nova de ... já ordenada (bom para criar uma variavel com valor de uma lista oragnizada, etc...)
- sum(..., ...) -> vai somar todos o valores dentro de ()
- a.count("b") -> devolve quantas vezes "b" aparece em "a"
- a.index("b") -> devolve o índice de "b"
- "a"[nº] -> vai assumir o valor da lista/dict/tuple/string "a" com o índice "nº"
- "a"["B":""C"] -> vai assumir os valores apartir do valor com índice B ate valor com índice C(não inclui C)


**Operadores**
- /==🟠== -> divisão real ( 7/2 = 3.5)
- // -> divisão inteira (7//2 = 3) encontra o nº que multiplicado pelo divisor fica mais próximo do numerador
- % -> resto (7%2 = 1) o que faltava para a multiplicação da divisão inteira dar o numerador
- ** -> potencia (2 ** 3 = 8)
- divmod() -> divmod(5, 2) = (2,1) retorna um tuple já com divisão inteira e resto

**Funções**
- def ..._...(a:float, b:int): -> cria uma função e diz de que tipo são o valores necessários
- assert ... -> vai verificar ... e devolver um bool

**Ciclos**
- while ... -> ciclo vai continuar a correr enqt a condição for verdadeira, ou seja, é nessecario atualiza-la internamente para que n seja infinita.
- for "a" in "b" -> ciclo vai correr um nº de vezes igual a quantidade de valores de "b" (se "b" for uma lista isto será o nº de valores da lista, se for uma string então será o nº de letras, etc...)
- for i in range(nº) -> ciclo vai rodar nº vezes

**Guardar informação**
- tuple = (... , ...) -> cria um tuple com valores ... (estes valores são imutáveis)
- list = [... , ...] -> cria uma lista com valores ... (estes valores são mutáveis)
- "a".append(...) -> vai adicionar o valor ... no final da lista "a"
- "a".extend([... , ...]) -> vai adicionar vários elementos em simultâneo no final lista
- "a".insert(nº, ....) -> vai inserir o valor ... no índice "nº" da lista "a" (o valor anterior q correspondia a esse índice sobe um índice e n desaparece)
- "a".copy -> devolve uma copia que pode ser alterada sem que a original sofra essas alterações
- del.list[nº] -> remove o valor da lista com índice "nº"
- "a".remove(...) -> procura ... em "a" e remove-o
- "a"[::-1] -> devolve a lista em ordem inversa
- "qualquer pontuação ou caracter".join(["a", "b"]) -> vai juntar os elementos das listas separando-os com o caracter escolhido, transformando as listas em string ("b" e o caracter escolhido podem ser nulos)
- b" = list.pop(nº) -> "b" passa a ter o valor do valor com índice "nº" da lista e este desaparece da mesma (nº pode ser nulo e o índice é automaticamente -1)
- dict = {"a":... ,"b":...} -> cria um dicionário com valores ... ligados a etiquetas "a" e "b" 
- dict["a"] -> assume o valor ligado á chave "a" (retorna KeyError se a chave n existir)
- dict.get["a"] -> também assume o valor ligado à chave mas retorna None se esta n existir
- dict["a"] = "...." -> adiciona/atualiza uma chave "a" com valor ... atribuído
- dict.update({"a": ... , "b": "...."}) -> adiciona varias chaves com valores atribuídos
- del dict["a"] -> remove a chave "a" e o valor atribuído do dicionário
- dict.clear() -> esvazia completamente o dicionário
- "b" = dict.pop(....) -> "b" passa a ter o valor correspondente à chave .... de "a" e estes desaparece de "a"
- dict.popitem() -> remove e devolve o ultimo par em forma de tuple
- a.keys() -> vai assumir o valor de todas as chaves do dict "a"
- a.values() -> vai assumir o valor de todas os valores do dict "a"

**Strings**
" Olá, Mundo  "
- s.strip() -> "Olá, Mundo!"  (remove espaços nas pontas)
- s.lower() -> "  olá, mundo!  "
- s.upper()  -> "  OLÁ, MUNDO!  "
- s.replace("Mundo", "Python") -> "Olá, Python!" (serve para trocar letra/palavra, tirar espacos ou carateres especiais)
- "a,b,c".split(",")  -> ['a',  'b',  'c']
- "-".join(["a", "b"])  -> "a-b"  (inverso do split)
- "python".startswith("py") -> True
- "python".endswith("on", "pode_ter_varios")  -> True
- "python".find("th")  -> 2 é o índice  (devolve -1 se não encontrar)
- "banana".count("a")  -> 3 é quantidade de vezes
- f"{1000000:,}" -> 1,000,000 
- f"tirou {nota:.1f}" -> se a nota for 13,134 vai retornar 13,1

- s = "abcdef"
s[0]   -> 'a'
s[-1]  -> 'f'
s[1:4] -> 'bcd'
s[::2]   -> 'ace'  (de 2 em 2)
s[::-1]  -> 'fedcba'  (inverter)
s[:3]      # 'abc'   (primeiros 3)
s[3:]      # 'def' (do índice 3 até ao fim)
s[-3:]     # 'def'   (últimos 3)
s[:-1]     # 'abcde' (tudo menos o último)
s[1:-1]    # 'bcde'  (tira primeiro e último)
s[1::2]    # 'bdf'  (de 2 em 2, a começar no índice 1)

- "123".isdigit()  ->True
- "abc".isalpha()  ->True
- "abc123".isalnum() -> True
- "   ".isspace()  -> True
- "abc".islower()  -> True
- "ABC".isupper() -> True
- "Olá Mundo".istitle() -> True (cada palavra começa com maiúscula)

- p = "abc123"
any(c.isdigit() for c in p) -> True  (tem pelo menos um dígito)
all(c.isalpha() for c in p) -> False (nem todos são letras)

- import string
p = "abc123!"
any(c in string.punctuation for c in p)  -> True (tem símbolo)

- "palavra".encode("utf-8") -> vai codificar para utf-8
- "palavra".decode("utf-8") -> vai descodificar para utf-8

- print("olá\nmundo") -> vai printar ola e mundo em 2duas linha diferentes
- print("olá\ \mundo") -> vai printar olá\mundo
- print("ela disse \ "ola\ "") -> permite que haja "" dentro e que os printe(isto funciona com qlqr carater especial)
- print(r"qlqr \coisa:;.!") -> vai apresentar os careteres especiais como eles estão
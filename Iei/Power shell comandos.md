- man "comando qlqr"---> dar a explicação de um comando

- dir *ou* ls--->mostrar o que ha na pasta atual

- echo----> imprimir argumentos

- date----->dar a data

- cd----> mudança de diretorio (sendo "." o diretorio atual e ".." o diretorio pai do atual)

- pwd ---> vai para a path absoluta do diretorio atual

- mkdir "n.diretorio"---->cria um diretorio dentro do atual

- mkdir -p "n.dir/n.dir/n.dir"----> cria diretorios emsucessao (uns dentro dos outros)

- touch "n.ficherio".txt ---> cria um ficheiro de texto no diretorio atual

- touch"C:\Users\.....\"n.ficherio".txt\"  ---->  cria um ficheiro de texto no diretorio escolhido

- "something" > "n.ficheiro" -----> insere/substitui conteudo no ficheiro escolhido

- "something" >> "n.ficheiro" ou nano "n.ficheiro"  ----> adiciona mais conteudo ou edita o ficheiro escolhido 

- tab ----> permite autocomplete ou mostrar todas as opções ao **carregar-se 2vzs

- cat "n.ficheiro"-----> mostra o que esta dentro do ficheiro

- del ou rm "n.ficheiro".txt ----> remove o ficheiro escolhido do diretorio

- del ou rm .txt ----> Remove todos os tipos de ficheiro txt do diretorio

- rmdir "n.diretorio" ----> remove o diretorio escolhido

- del C:\Users\.....\"n.ficherio".txt\" ----> remove o ficheiro dum diretorio escolhido

- echo $PATH ---> lista os diretorios onde ha a procura de ficheiros executaveis

- sort "n.ficheiro" ---> ordena lexicograficamente as linhas do ficheiro e imprime o resultado

- sort "n.ficheiro" ---> ordena o inverso do lexicograficamente

- sort -n "n.ficheiro" ---> ordena as linhas alfabeticamente e numericamente

- uniq "n.ficheiro" ----> remove as linhas duplicadas que estão juntas

- head -n "nºlinhas" "n.ficheiro" ---> mostra o nª escolhido de linhas do inicio do ficheiro escolhido

- tail -n "nºlinhas" "n.ficheiro" ---> mostra o nª escolhido de linhas do final do ficheiro escolhido

- grep "palavra" "n.ficheiro" ---> procura a palavra escolhida dentro do ficheiro (se procurarmos [0-9] ele mostrará todos os numeros de 0 a 9)

- grep -r "palavra" ---> procura a palavra em todos os ficheiro do diretorio atual e indica em qual esta

- grep -rl "palavra"--->indica em quais ficheiros esta palavra existe

- grep -r "palavra" | wc ---> diz qnts vezes a palavra aparece no ficheiros do diretorio atual

- sed 's/"1palavra/"2palavra" ' .txt ----> mostra como os ficheiros .txt seriam se todas as palavras1 fossem substituidas pelas 2 

- sed -i 's/"1palavra/"2palavra" ' .txt ----> altera realmente a palavra1 pela 2 nos ficheiros do diretorio atual (se quisermos alterar em sub diretorios meter * / * sem espaço ante de .txt)

- find .  -type f name "*.txt" --> procura todos os ficheiros do tipo txt do diretorio (pode se por -size "tamanho para filtrar por tamanho ou -ctime "nº horas" )

- find .  -type f name "*.txt" exec sed -i 's/"1palavra/"2palavra" --> altera realmente a palavra1 pela 2 nos ficheiros .txt

- cp "n.ficheiro" ~/"n.file"/ ---> copia o ficheiro e manda a copia para o file

- mv "n.ficheiro" "n.file" ---> move o ficheiro para o file escolhido

- mv "n.ficheiro" "n.ficheiro" --> troca o nome do ficheiro

- awk '{print $"nºcoluna" "palavra" $"nº2coluna"}' arquivo.txt --> mostra as colunas selecionadas do ficheiro e substitui  no local selecionado o que estava antes pela palavra escolhida

- awk '/"palavra"/ {print $0}' log.txt  ---> mostra apenas as linhas q contêm a palavra

 - echo $? ---> retorna 0 se o comando anterior correu bem ou outro numero se não tiver corrido bem

- chmod "x ou r ou w" "n.ficheiro" --> muda as propriedades do ficheiro (se pode ser escrito/lido/executavel)

- pkill "n.processo" --> termina o processo escolhido

- pgrep "n.processo" --> pode ser usado para verificar se o processo ja terminou(se nao printar nada)

 - kill -9 "nº.PID" ---> termina um processo atraves do seu PID (identificador de processo)





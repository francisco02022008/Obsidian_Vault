- git init -> para inicializar um repositorio local

- git remote add origin https://github.com/"nome da conta" /"nome repositório" -> associa o repositorio local com o remoto (criar primeiro o remoto no github)

- git add "nome ficheiro" -> adiciona o ficheiro ao repositório local (para o git começar a dar track nele)

- git add .  -> adiciona todos os ficheiros ao repositório local 

- git commit -m "descrição" -> guarda as alterações na branch

- git status -> apresenta que ficheiros estão no repositório local e o que foi alterado

-  git push -u origin main -> envia as alterações para o repositório remoto (proxima vez, desde que se esteja na main só é preciso dar "git push")

- git branch --set-upstream-to=origin/main master -> caso o repositorio local for "master" em vez de "main", isto corrige e possibilita o push

- git remote -v -> dá nos o url do repositorio remoto para o qual vamos mandar alterações

- git clone "url do repositorio remoto" -> para fazer uma copia local que posso alterar

- git switch -c "nome branch" -> cria uma branch com esse nome e entra nela

- git branch -> apresenta nos todas as branches disponiveis

- git switch main/"nome branch" -> para movimentar entre branches

- git merge "nome branch" -> estando na main, isto vai juntar as alterações da branch a main

- git branch -d "nome branch" -> elimina a branch

- git push origin "nome branch" -> vai enviar a branch para o repositório remoto para depois fazer pull request e juntar á origin
1. Criar repositório no GitHub

Vai a github.com
 e faz login.

Clica no botão New repository (ou “Novo repositório”).

Dá um nome ao repositório.

Escolhe se é público ou privado.

Não é obrigatório criar README, .gitignore ou licença agora (podes fazer depois).

Clica Create repository.

2. Preparar a pasta local

Abre o VS Code na pasta do teu projeto.

Abre o Terminal integrado (Ctrl + `).

Inicializa Git se ainda não tiver:

git init


Adiciona todos os ficheiros:

git add .


Faz o primeiro commit:

git commit -m "Primeiro commit"

3. Ligar ao GitHub

Copia a URL do repositório GitHub (ex: https://github.com/username/repo.git).

No terminal, liga o remoto:

git remote add origin URL_DO_REPOSITORIO


Envia os ficheiros para o GitHub:

git push -u origin main

Resumo rápido

Criar repositório no GitHub.

Inicializar Git localmente e fazer commit.

Ligar o repositório local ao remoto.

Enviar (push) para GitHub.

Depois disso, o teu código está online e pronto para partilhar.
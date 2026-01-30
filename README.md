# Lista de comandos git

## Comandos de Fluxo Diário (Essenciais)

#### git status
Verifica o estado atual do repositório, listando arquivos modificados, novos ou prontos para commit.
#### git add <arquivo> ou git add .
Adiciona mudanças à área de preparo (staging area).
#### git commit -m "mensagem"
Grava as alterações com um histórico descritivo.
#### git push origin <branch>
Envia os commits locais para o repositório remoto.
#### git pull origin <branch>
Recebe e mescla as alterações do repositório remoto no local.
#### git clone <url>
Baixa um repositório remoto para a máquina local.

## Gerenciamento de Branches e Histórico

#### git branch
Lista, cria ou deleta branches.
#### git checkout -b <nome-branch>
Cria uma nova branch e muda para ela imediatamente.
#### git checkout <nome-branch>
Alterna entre branches existentes.
#### git merge <branch>
Incorpora o histórico de uma branch na branch atual.
#### git log --oneline
Exibe o histórico de commits de forma resumida.
#### git diff
Mostra as diferenças detalhadas entre arquivos não preparados.

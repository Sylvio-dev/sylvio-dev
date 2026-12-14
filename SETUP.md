# Como conectar o repositório do GitHub ao VS Code e aplicar as alterações

## 1. Clonar o repositório para o computador

O repositório especial do perfil é `Sylvio-dev/Sylvio-dev`. Para visualizar no VS Code os mesmos arquivos e pastas que aparecem no GitHub, primeiro faça uma cópia local (clone).

### Opção A — Pela interface do VS Code

1. Abra o VS Code.
2. Pressione `Ctrl + Shift + P` para abrir a Paleta de Comandos.
3. Digite `Git: Clone` e selecione essa opção.
4. Cole o endereço:

   `https://github.com/Sylvio-dev/Sylvio-dev.git`

5. Escolha uma pasta do computador onde deseja guardar o projeto.
6. Quando o VS Code perguntar se deseja abrir o repositório clonado, escolha **Open/Abrir**.
7. Na lateral esquerda, abra o Explorer (`Ctrl + Shift + E`). As pastas e arquivos do repositório aparecerão ali.

Se o Git solicitar autenticação, conclua o login pelo navegador.

### Opção B — Pelo terminal

Abra o terminal do VS Code (`Ctrl + '`) e execute, em uma pasta onde queira guardar o repositório:

```bash
git clone https://github.com/Sylvio-dev/Sylvio-dev.git
cd Sylvio-dev
code .
```

O comando `code .` abre a pasta clonada no VS Code. Se esse comando não estiver disponível, use **File > Open Folder** e selecione a pasta `Sylvio-dev`.

## 2. Entender o que aparece no Explorer

O Explorer mostra os arquivos do branch atualmente selecionado. O clone normalmente abre o branch padrão do repositório, que nas capturas enviadas aparece como `main`.

Para confirmar o branch atual, veja o nome no canto inferior esquerdo do VS Code ou execute:

```bash
git branch --show-current
git branch -a
```

O segundo comando lista os branches locais e remotos conhecidos. Para atualizar a lista de branches remotos, execute:

```bash
git fetch origin
```

## 3. Remover o workflow antigo no branch main

Primeiro, certifique-se de estar no branch `main`:

```bash
git switch main
```

No Explorer, navegue até:

```text
.github/
└── workflows/
    └── blank.yml
```

Clique com o botão direito em `blank.yml` e escolha **Delete/Excluir**. Esse é o workflow antigo que gerava a animação Snake.

Se preferir usar o terminal, execute:

```bash
git rm .github/workflows/blank.yml
```

Se o arquivo já tiver sido removido, não execute esse comando.

## 4. Limpar os arquivos gerados no branch output

As capturas mostram os arquivos da cobrinha no branch `output`. Esse é um branch separado do `main`; por isso, a limpeza precisa ser feita nele, em um commit próprio.

Atualize as referências e confira se o branch existe:

```bash
git fetch origin
git branch -r
```

Se aparecer `origin/output` e você ainda não tiver um branch local `output`, crie-o e mude para ele:

```bash
git switch --track origin/output
```

Se já existir localmente, use apenas:

```bash
git switch output
```

Agora o Explorer exibirá os arquivos do branch `output`. Confira se existem estes arquivos na raiz:

```text
github-contribution-grid-snake.gif
github-contribution-grid-snake.svg
```

Exclua somente esses arquivos antigos. Pelo terminal, se ambos existirem:

```bash
git rm github-contribution-grid-snake.gif github-contribution-grid-snake.svg
git status
git commit -m "chore: remove arquivos antigos do snake"
git push origin output
```

Se apenas um deles existir, informe no `git rm` somente o nome existente. Não apague outros arquivos do branch sem antes conferir sua finalidade.

Depois, volte ao branch principal:

```bash
git switch main
```

## 5. Atualizar o README e adicionar os assets

Com o branch `main` selecionado:

1. Substitua o `README.md` atual pelo `README.md` deste pacote.
2. Na raiz do repositório, crie uma pasta chamada `assets` (se ainda não existir).
3. Dentro de `assets`, coloque `profile-banner.svg` e `linkedin-badge.svg`.
4. No `README.md`, localize `SEU-USUARIO-LINKEDIN` e troque pelo identificador real do seu perfil. Exemplo: para `https://www.linkedin.com/in/sylvio-miguel/`, use `sylvio-miguel`.
5. Confira se Instagram e e-mail são os contatos que deseja divulgar publicamente.

A estrutura final do branch `main` ficará assim:

```text
Sylvio-dev/
├── README.md
└── assets/
    ├── profile-banner.svg
    └── linkedin-badge.svg
```

O diretório `.github/workflows/blank.yml` não deve mais existir. Outros arquivos e pastas do repositório devem ser mantidos, a menos que você tenha confirmado que não são utilizados.

## 6. Conferir, criar o commit e enviar ao GitHub

No terminal, ainda dentro da pasta do repositório e no branch `main`, execute:

```bash
git status
git add -A
git commit -m "docs: atualiza README do perfil"
git push origin main
```

`git status` permite revisar o que será enviado. `git add -A` prepara tanto os arquivos novos/alterados quanto a exclusão do workflow. Confira a lista antes de executar `git commit`.

## 7. Conferência no GitHub

1. Abra `https://github.com/Sylvio-dev/Sylvio-dev`.
2. Confirme se o README novo aparece na página inicial do perfil.
3. Clique em `assets` e confirme que os dois SVGs foram enviados.
4. Abra **Actions** e confira se o workflow antigo do Snake não está mais ativo.
5. Se desejar, abra a lista de branches e confira se a limpeza do branch `output` foi enviada.

## Observações

- O arquivo `SETUP.md` é apenas um guia local; não precisa ser enviado ao repositório público.
- Não é necessário instalar Python, Node.js ou outras dependências para usar este README.
- Os cards de estatísticas e os badges dependem de serviços externos; se algum serviço estiver indisponível, o card pode demorar a carregar.
- Se o Git informar que há alterações remotas que você ainda não possui, não use `git push --force`. Primeiro atualize o repositório e revise as diferenças.

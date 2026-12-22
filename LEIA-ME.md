# T3 Code com o tema Mata, pronto para usar

Interface personalizada para o app de desktop do [T3 Code](https://github.com/pingdotgg/t3code), já montada. Tem Spaces, Inbox, bots, Tasks, Notes, Skills & MCPs, Caffeine e o tema Mata. É um projeto pessoal, não oficial.

Feita para o T3 Code **0.1.17**. Confira a sua versão em **About T3 Code**: em outra, algo pode não funcionar.

## Instalar no Windows

1. Instale o [T3 Code](https://t3.codes/download) e o [Git](https://git-scm.com).
2. No PowerShell, baixe esta pasta e copie o tema:

   ```powershell
   git clone https://github.com/teixeirabrunovmt-a11y/t3code-mata.git "$HOME\t3code-mata"
   cd "$HOME\t3code-mata"
   New-Item -ItemType Directory -Force "$HOME\.t3\userdata\themes"
   Copy-Item tema\* "$HOME\.t3\userdata\themes"
   ```

3. No T3 Code, aperte **Alt**, abra **View → Use Custom Frontend…**, escolha a pasta `app` de dentro de `t3code-mata` e clique em **Trust and Use**.
4. Em **Settings → Appearance**, escolha **Mata**.
5. Opcional: no atalho do T3 Code, use **Propriedades → Alterar ícone** e escolha `mata-t3.ico`.

Não mova nem apague a pasta depois: o T3 Code abre a interface a partir dela. Para voltar à interface original, use o mesmo menu **View**.

Spaces, bots, tarefas e anotações ficam guardados em cada computador e começam vazios.

## Atualizar

```powershell
cd "$HOME\t3code-mata"
git pull
Copy-Item tema\* "$HOME\.t3\userdata\themes"
```

A janela do T3 Code recarrega sozinha.

## Código e licença

O código está no fork [teixeirabrunovmt-a11y/t3code](https://github.com/teixeirabrunovmt-a11y/t3code), branch `spaces`. A licença é MIT, a mesma do T3 Code. As licenças das bibliotecas estão em `app/third-party-licenses.json`. A fonte Alegreya Sans, usada no tema, está sob a [SIL OFL](https://openfontlicense.org).

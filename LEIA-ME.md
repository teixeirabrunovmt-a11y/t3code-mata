# T3 Code com os temas Névoa e Mata, pronto para usar

Interface personalizada para o app de desktop do [T3 Code](https://github.com/pingdotgg/t3code), já montada. Tem Spaces, Inbox, captains, Tasks, Notes, Skills & MCPs, Caffeine e dois temas: Névoa (serras com neblina) e Mata (floresta com araucárias). É um projeto pessoal, não oficial.

Feita para o T3 Code **0.1.17**. Confira a sua versão em **About T3 Code**: em outra, algo pode não funcionar.

## Instalar no Windows

1. Instale o [T3 Code](https://t3.codes/download) e o [Git](https://git-scm.com).
2. No PowerShell, baixe esta pasta e copie os temas:

   ```powershell
   git clone https://github.com/teixeirabrunovmt-a11y/t3code-mata.git "$HOME\t3code-mata"
   cd "$HOME\t3code-mata"
   New-Item -ItemType Directory -Force "$HOME\.t3\userdata\themes"
   Copy-Item tema\* "$HOME\.t3\userdata\themes"
   ```

3. No T3 Code, aperte **Alt**, abra **View → Use Custom Frontend…**, escolha a pasta `app` de dentro de `t3code-mata` e clique em **Trust and Use**.
4. Em **Settings → Appearance**, escolha **Névoa** ou **Mata**.
5. Opcional: no atalho do T3 Code, use **Propriedades → Alterar ícone** e escolha `nevoa-t3.ico`. O `mata-t3.ico` é a versão com árvores.

Não mova nem apague a pasta depois: o T3 Code abre a interface a partir dela. Para voltar à interface original, use o mesmo menu **View**.

Spaces, captains, tarefas, anotações, grupos e tags de skills ficam guardados em cada computador e começam vazios.

## Atualizar

```powershell
cd "$HOME\t3code-mata"
git pull
Copy-Item tema\* "$HOME\.t3\userdata\themes"
```

A janela do T3 Code recarrega sozinha. Se um tema novo não aparecer na lista, reinicie o app.

## Captains

Um captain é um agente que cuida de projetos: você conversa com ele, e ele abre e acompanha outras threads. Crie em **New captain**, na barra lateral, com um nome, um rosto e os projetos. Ele pergunta antes de fazer merge ou publicar.

## O painel de skills

Dois scripts em `skills/` alimentam o painel Skills & MCPs. Rode os dois uma vez por dia, com uma automação do T3 Code. Nenhum muda as skills.

- `node skills/skill-usage.mjs`: conta quantas vezes cada skill foi usada. `--skip <palavra>` ignora as conversas de pastas com essa palavra.
- `node skills/skill-updates.mjs`: identifica o autor de cada skill e confere se há versão nova. Precisa do `git`.

O autor vem do `npx skills add`. Para skills instaladas de outro jeito, escreva `~/.t3/scratch/skill-sources.json`:

```json
{
  "skills": {
    "minha-skill": { "source": "dono/repo", "name": "nome-la", "author": "Nome que aparece" }
  },
  "unmanaged": ["skill-que-um-app-atualiza"]
}
```

`name` e `author` são opcionais. Para sugerir grupos no painel, escreva `~/.t3/scratch/skill-groups.json` com `{ "version": 1, "id": "1", "groups": [{ "name": "Design", "skills": ["impeccable"] }] }`.

## Código e licença

O código está no fork [teixeirabrunovmt-a11y/t3code](https://github.com/teixeirabrunovmt-a11y/t3code), branch `spaces`. A licença é MIT, a mesma do T3 Code. As licenças das bibliotecas estão em `app/third-party-licenses.json`. A fonte Alegreya Sans, usada nos temas, está sob a [SIL OFL](https://openfontlicense.org).

# Projeto Zeus — Integração de banco de dados do diário/vitrine

Estruturado em 2026-12-15, com o site novo publicado em
<https://le-lucas.github.io/Projeto_Zeus/>.

- **Projeto Firebase:** `projeto-zeus-a2f3e`
- **Banco:** Cloud Firestore
- **Documento do diário:** `sistema/zeus_v15_data`
- **Regras prontas:** `firestore.rules` (neste repositório)
- **Ferramenta de backup/restauração:** `ferramentas-backup.html` (neste repositório)

## 1. Modelo de dados

### Atual (em produção, mantido)

Um único documento guarda tudo. É o formato que o site já lê e grava, o
backup de 2026-12-15 usa, e o fallback embutido (`dados-fallback.js`)
espelha. Tamanho atual: ~13 KB de JSON (limite do Firestore por documento:
1 MiB), então há folga de anos para este uso.

```
sistema/zeus_v15_data
├── cronica:      [ {title, text, img, date}, ... ]          (22 registros)
├── personagens:  [ {name, img, biografia, skills:[{n,v}],
│                    phys:{For,Des,Vig}, soc:{Car,Man,Apa},
│                    ment:{Int,Rac,Per}, virt:{Cor,Aut,Con},
│                    vitals:{Hum,Von}}, ... ]                  (6 registros)
├── figuras:      [ {title, text, img, date}, ... ]          (2 registros)
├── projeto_zeus: [ {title, text, img, date}, ... ]          (1 registro)
└── resistencia:  [ {title, text, img, date}, ... ]          (1 registro)
```

Campos por categoria:

| Categoria | Campos | Observações |
|---|---|---|
| `cronica` | `title`, `text`, `img`, `date` | Ordem do array = ordem de leitura (prólogo → epílogo). `img` pode ser vazio. |
| `personagens` | `name`, `img`, `biografia`, `skills[]`, `phys/soc/ment/virt`, `vitals` | Fichas da mesa. Atributos 1–5, `Hum`/`Von` 1–10, perícias `{n: nome, v: 1–5}`. |
| `figuras` | `title`, `text`, `img`, `date` | Figuras notáveis antigas da mesa. |
| `projeto_zeus` | `title`, `text`, `img`, `date` | Ex.: "Experimento 001". |
| `resistencia` | `title`, `text`, `img`, `date` | Registro antigo, pode estar vazio de texto. |

**Identidade hoje:** registro é identificado pela posição no array. Funciona
para um editor só, mas é frágil se um dia houver edição simultânea ou links
diretos para um registro.

**Cards novos x registros:** os cards públicos aprovados (nome, função e
básico sem spoiler, fonte por facção) **não moram no banco**: estão fixos no
`script1.js` (constante `CARDS`), porque são vitrine editorial, não dado da
mesa. A ligação é: cards aprovados aparecem primeiro em Personagens/Figuras/
Projeto Zeus/Resistência; personagens criados no diário (`db.personagens`)
aparecem depois, como "Arquivo da mesa", editáveis pelo login. Crônicas vêm
só do banco (ou do fallback).

### Proposto (quando crescer — não migrar sem necessidade)

Uma coleção por categoria, um documento por registro, ID estável em slug:

```
cronicas/prologo-o-fim-silencioso   {title, text, img, date, ordem, atualizadoEm}
personagens/adao                   {name, img, biografia, skills, phys, soc, ment, virt, vitals, ordem}
figuras/alice-moor                 {title, text, img, date, ordem}
projeto_zeus/experimento-001       {title, text, img, date, ordem}
resistencia/a-resistencia          {title, text, img, date, ordem}
cards/alice-moor                   {categoria, name, func, cls, img, basic, ordem,
                                    visivel: true, registroId: "figuras/alice-moor"}
meta/site                          {versao, atualizadoEm}
```

Ganhos: regra de segurança valida campo a campo, edição de um registro não
reescreve o diário inteiro, ID estável permite link direto e histórico por
registro. Custo: reescrever leitura/gravação do site e migrar com script a
partir do backup. **Recomendação:** ficar no modelo atual até um destes
sinais aparecer — documento perto de 500 KB, segundo editor, ou vontade de
link direto por crônica/personagem.

## 2. Regras de segurança

Arquivo `firestore.rules` neste repositório, pronto para colar em
**Firestore Database → Regras** no console, trocando apenas
`SEU-EMAIL-EDITOR-AQUI` pelo e-mail do usuário editor. Resumo do que ele faz:

- Leitura pública **só** de `sistema/zeus_v15_data` (a vitrine precisa).
- Criar/atualizar **só** logado com o e-mail do editor.
- Validação básica: só as cinco listas conhecidas, todas listas, tetos de
  tamanho (200 crônicas/personagens, 100 figuras, 50 projeto/resistência) e
  `cronica` nunca vazia — uma escrita errada não apaga o diário inteiro.
- Excluir o documento: proibido para todo mundo.
- Qualquer outro caminho do banco: leitura e escrita negadas.

Limite honesto: com tudo num documento só, a regra valida a estrutura de
cima, não cada campo de cada registro (nome vazio, atributo fora de 1–5).
Isso continua validado no formulário do site, e só o editor grava. Validação
campo a campo na regra é um dos ganhos do modelo proposto acima.

Não exigimos `email_verified` na regra de propósito: usuário criado à mão no
console nasce não verificado, e exigir verificação trancaria o próprio
editor para fora.

## 3. Autenticação (console do Firebase)

Passo a passo exato, uma vez só, na conta Google dona do projeto:

1. Abra <https://console.firebase.google.com> e entre no projeto
   **projeto-zeus-a2f3e**.
2. Menu lateral → **Authentication** → aba **Sign-in method** (Método de login).
3. Em **Provedores nativos**, clique **E-mail/senha**, ative a primeira chave
   (E-mail/senha) e salve. Deixe "Link de e-mail (login sem senha)" desligado.
4. Aba **Users** (Usuários) → **Adicionar usuário** → e-mail e senha do
   editor (só Leandro; senha forte, guardada no gerenciador de senhas dele).
5. Menu lateral → **Firestore Database** → aba **Regras**.
6. Apague o conteúdo, cole o `firestore.rules` deste repositório trocando
   `SEU-EMAIL-EDITOR-AQUI` pelo e-mail do passo 4, e clique **Publicar**.
7. Teste: abra o site, clique `[ ACESSO_RESTRITO ]`, entre com esse e-mail e
   senha — deve aparecer "ACESSO AUTORIZADO — EDIÇÃO LIBERADA" e os botões de
   editar. Saia e confirme que visitante volta a só ler.

**Como o site usa:** o botão `[ ACESSO_RESTRITO ]` abre o modal de login e
chama `signInWithEmailAndPassword` do Firebase Auth. Logado, a interface
mostra adicionar/editar/excluir e o `persist()` grava; deslogado, os botões
somem **e** as regras recusam qualquer escrita mesmo fora do site. Esconder
botão é conforto; quem fecha o banco é a regra do passo 6.

## 4. Sincronização site x banco

- **Abrir o site:** renderiza na hora a partir do fallback embutido
  (`dados-fallback.js`, cópia do backup de 2026-12-15); em seguida o
  Firestore assina o documento (`onSnapshot`) e substitui pelos registros
  atuais. Mudança no banco aparece para quem está com a página aberta, sem
  recarregar.
- **Banco fora do ar / sem internet / arquivo aberto da pasta:** o fallback
  continua na tela; nunca página em branco. Editar nesse modo é recusado com
  mensagem (editar é pelo site publicado, logado).
- **Documento vazio ou sem conteúdo:** o site ignora e mantém o fallback; a
  regra também impede gravar `cronica` vazia. Conteúdo não some por acidente.
- **Criar/editar/excluir logado:** o formulário valida (nome/título
  obrigatório, atributos como marcados), altera a cópia local e grava o
  documento inteiro com `setDoc`. Sucesso ou erro aparecem na tela. Como é um
  editor só, não há conflito de edição simultânea na prática; se duas abas
  editarem ao mesmo tempo, vale a última gravação.
- **Teste local:** `index.html?teste-local=1` libera o formulário sem login e
  **nunca** grava no banco público.

## 5. Backup e restauração

**Backup que já existe:** exportação de 2026-12-15 (32 registros: 22
crônicas, 6 personagens, 2 figuras, 1 Projeto Zeus, 1 Resistência) em JSON e
Markdown, guardada fora do banco, na pasta de trabalho do projeto. O
`dados-fallback.js` do site é uma segunda cópia viva desse estado.

**Rotina simples daqui para frente:**

1. Antes de qualquer edição grande (e uma vez por mês, por hábito), abra
   `ferramentas-backup.html` no site publicado, entre com o login do editor e
   clique **EXPORTAR JSON DO BANCO**. Guarde o arquivo datado fora do Firebase.
2. Mantenha pelo menos os três backups mais recentes.

**Restaurar (inclusive a partir do backup de 2026-12-15):**

1. Exporte primeiro um backup do estado atual (passo acima), para poder voltar.
2. Na mesma ferramenta, logado como editor, escolha o arquivo JSON do backup
   e clique **RESTAURAR**. Ela confere as cinco listas, recusa backup sem
   crônicas, pede confirmação mostrando as contagens e só então grava.
3. Abra o site e confira crônicas e cards; quem estiver com a página aberta
   recebe a restauração em tempo real.

A ferramenta não é ligada ao site público, tem `noindex` e, mesmo aberta por
terceiros, só grava com o login do editor — as regras recusam o resto.

## 6. O que só Leandro faz x o que já está pronto

**Só Leandro, no console (uma vez):**

1. Entrar no console do Firebase com a conta Google dele e abrir o projeto
   `projeto-zeus-a2f3e`.
2. Ativar E-mail/senha em Authentication (seção 3, passos 2–3).
3. Criar o usuário editor com e-mail e senha dele (passo 4).
4. Colar as regras trocando o e-mail placeholder e publicar (passos 5–6).
5. Testar o login pelo `[ ACESSO_RESTRITO ]` (passo 7) e avisar o resultado.

**Já pronto, sem ele:**

- Modelo atual documentado e modelo proposto desenhado, sem migração forçada.
- `firestore.rules` pronto para colar, com validação e anti-apagamento.
- `ferramentas-backup.html` de exportar/restaurar, publicada junto do site.
- Site já lê do banco com fallback embutido, login pelo
  `[ ACESSO_RESTRITO ]`, edição só logado e teste local que não toca no banco.
- Backup de 2026-12-15 exportado e guardado fora do banco.

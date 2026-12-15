# Projeto Zeus — Diário de Bordo / Vitrine

Diário web do universo Projeto Zeus: crônicas da mesa, personagens, figuras notáveis, Projeto Zeus e Resistência, com cards sem spoilers no padrão aprovado (sem cabeçalho, arte, nome embaixo na fonte da facção e função básica, vermelho e preto com holograma overlay).

## Arquivos

- `index.html`, `styles1.css`, `script1.js` — site estático (GitHub Pages).
- `assets/` — artes próprias dos cards em WebP otimizado.
- Registros das crônicas e personagens da mesa vivem no Firestore (`sistema/zeus_v15_data`), leitura pública.

## Edição protegida

Visitante só lê: botões de adicionar/editar/excluir não aparecem e as funções de escrita exigem login. A edição é liberada pelo botão `[ ACESSO_RESTRITO ]`, com login Firebase (e-mail e senha da conta autorizada).

**Importante:** esconder botão não fecha o banco. Para fechar de verdade, no Console do Firebase do projeto `projeto-zeus-a2f3e`:

1. Authentication → ativar provedor E-mail/senha e criar o usuário editor (só Leandro).
2. Firestore Database → Regras → publicar:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /sistema/zeus_v15_data {
      allow read: if true;
      allow write: if request.auth != null && request.auth.token.email == "SEU-EMAIL-AQUI";
    }
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

Troque `SEU-EMAIL-AQUI` pelo e-mail do usuário editor criado no passo 1. Sem isso, quem conhecer o caminho do documento ainda pode tentar escrever direto no banco, mesmo sem ver os botões.

## Criação de personagem

Formulário completo: nome (obrigatório), imagem, biografia, perícias com bolinhas e todos os atributos (físicos, sociais, mentais, virtudes, Humanidade e Força de Vontade) salvos exatamente como marcados. Validação e feedback de erro/sucesso na tela. Criar, editar e excluir só com login autorizado.

Teste local sem tocar no banco público: abrir `index.html?teste-local=1`.

## Publicação

Subir o conteúdo desta pasta para a raiz do repositório `Le-Lucas/Projeto_Zeus` (substituindo `index.html`, `script1.js`, `styles1.css` e adicionando `dados-fallback.js`, `assets/` e este README). O GitHub Pages publica a partir da branch principal. Faça backup dos registros antes (exportação datada guardada fora do banco).

## Como abrir/testar (corrigido em 2026-12-15)

- **Direto da pasta:** extraia o zip e abra `site/index.html` com dois cliques. Funciona sem servidor: as 22 crônicas e os cards vêm dos registros embutidos em `dados-fallback.js`.
- **Publicado:** suba o conteúdo de `site/` (incluindo `dados-fallback.js` e `assets/`) para a raiz do repositório. Com internet, o Firestore substitui os dados embutidos pelos registros atuais; se o banco falhar, o conteúdo embutido continua aparecendo.
- **Editar:** só com login da conta autorizada pelo `[ ACESSO_RESTRITO ]` no site publicado. Visitante só lê. Para testar a criação de personagem sem tocar no banco: `index.html?teste-local=1`.

## Leitura completa da lore e ouvir capítulo (2026-12-15)

Na seção Crônicas, o índice do Livro I abre cada capítulo completo (prólogo, capítulos I–XV, interlúdio e epílogo final) a partir de `lore-capitulos.js`, gerado da lore expandida revisada sem alterar o texto. O botão "Ouvir capítulo" usa a síntese de voz do navegador (`speechSynthesis`, pt-BR), com pausar/continuar, parar, velocidade ajustável e destaque do parágrafo sendo lido — sem baixar arquivo e sem serviço externo; a voz é a do aparelho do leitor. Os registros da mesa continuam abaixo do índice, editáveis só com login, e os cards seguem sem spoilers como porta de entrada.

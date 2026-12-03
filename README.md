# Mochila Talk

App da Talk English Academy para alunos de 8 a 17 anos: aulas, frequência, nível, jogos de inglês e livros em PDF.
É um site estático (HTML, CSS e JavaScript), sem servidor e sem instalação.

## Arquivos

| Arquivo | Para que serve |
| --- | --- |
| `index.html` | O app inteiro |
| `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Permitem instalar o app na tela inicial do celular |
| `books/` | Pasta onde ficam os livros em PDF |
| `.nojekyll` | Diz ao GitHub Pages para publicar os arquivos como estão |

## Publicar no GitHub Pages (pelo navegador)

1. Entre em github.com e clique em **New repository**.
2. Dê um nome sem espaços, por exemplo `mochila-talk`, deixe **Public** e crie o repositório.
3. Clique em **uploading an existing file**, arraste **todos** os arquivos e a pasta `books` desta pasta (incluindo `.nojekyll`) e clique em **Commit changes**.
4. Vá em **Settings → Pages**.
5. Em **Build and deployment**, escolha **Deploy from a branch**, selecione a branch **main** e a pasta **/ (root)**, e clique em **Save**.
6. Espere 1 a 2 minutos. O endereço será `https://SEU-USUARIO.github.io/mochila-talk/`.

Dica: se o upload pelo navegador não mostrar o arquivo `.nojekyll` (alguns sistemas escondem arquivos que começam com ponto), não tem problema. O app funciona do mesmo jeito.

## Adicionar os livros em PDF

1. Coloque os PDFs na pasta `books/`, com nomes simples, sem espaços e sem acentos. Exemplo: `books/talk-kids-1.pdf`.
2. Abra o `index.html` no GitHub (ícone de lápis) e procure `const BOOKS=[`.
3. No livro correspondente, troque `file:null` por `file:'books/talk-kids-1.pdf'`. Ajuste também `title` e `tag` se quiser.
4. Clique em **Commit changes**. O selo "PDF em breve" some e o livro abre no leitor do app.

Limites: o upload pelo navegador aceita até 25 MB por arquivo. Para PDFs maiores, use o Git pela linha de comando (até 100 MB por arquivo).

## Trocar os dados de exemplo

No começo do script do `index.html`, na seção `dados de exemplo`:

- `SCHED`: dias e horários das aulas (`d` é o dia da semana, 0 = domingo, 2 = terça, 4 = quinta).
- `LEVELS`, `CUR_LEVEL`, `UNIT_NOW`: trilha de níveis e onde o aluno está.
- `HW`: lição de casa.
- `ABSENT`: quais das últimas 12 aulas aparecem como falta na frequência.

Hoje esses dados são iguais para todos os alunos. Para ter frequência, nível e lição de casa reais por aluno, o app precisa de um cadastro (login e um banco de dados). Esse é o próximo passo natural.

## Esconder o teste de PDF

Na lista de livros aparece um cartão "Teste o leitor de PDF". Para esconder dos alunos, troque `const SHOW_UPLOAD=true;` por `const SHOW_UPLOAD=false;`.

## Instalar no celular

- **Android (Chrome):** menu dos três pontos, **Instalar app** ou **Adicionar à tela inicial**.
- **iPhone (Safari):** botão de compartilhar, **Adicionar à Tela de Início**.

## Observações

- O progresso (XP, moedas, conquistas) fica salvo no navegador de cada aluno, no próprio aparelho.
- O app usa as fontes do Google Fonts e a biblioteca pdf.js (cdnjs), então precisa de internet para carregar a primeira vez.
- A voz dos jogos usa a leitura de texto do próprio aparelho. Se o celular estiver sem voz em inglês instalada, a pronúncia pode variar.

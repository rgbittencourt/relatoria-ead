# Código da página

`index.html` é o código da página **Relatoria EaD dos PPCs**, publicada no Claude (claude.ai) e compartilhada com a Equipe Multidisciplinar de EaD. Versão: **v1.5.3**.

## O que depende do Claude

A página usa recursos do ambiente de páginas do Claude, acessados por `window.claude.use(...)`:

- `db`: banco compartilhado com os cursos, as análises, a Biblioteca de normas (`normas`) e os prazos da equipe (`config`). Regras: `normas` e `config` só podem ser alterados por Editores da página.
- `user`: quem está usando, nível de acesso e busca de pessoas para a troca de relator.
- `mcp`: conectores da conta de cada pessoa. Google Drive (`search_files`, `read_file_content`, `copy_file`, `download_file_content`, `create_file`), Google Sheets (`update_values`) e Claude Docs (`batch`).
- `sample`: chamadas ao Claude para a pré-análise, os apontamentos da devolutiva e as sugestões da Biblioteca.

Aberta fora do Claude, a página mostra as telas, mas sem dados nem integrações.

## Bibliotecas externas

- JSZip 3.10.1 (cdnjs), para ler e gravar o DOCX da devolutiva no navegador.
- Fontes Source Serif 4, Source Sans 3 e IBM Plex Mono (Google Fonts).

## Imagens

`img/` traz as marcas usadas na página: Equipe Multidisciplinar de EaD (`equipe-mark*.svg`), Relatoria EaD (`relatoria-mark.svg`), IFSC (`ifsc-mark.png`) e INOVALAB (`inovalab-sig.png`).

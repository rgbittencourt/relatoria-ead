<p align="center"><img src="assets/assinatura-equipe-multidisciplinar.png" alt="Equipe Multidisciplinar de Educação a Distância · NEaD · IFSC Câmpus Florianópolis-Continente" width="640"></p>

# <img src="assets/marca-relatoria-ead.png" alt="" width="40" align="top"> Relatoria EaD

**Análise da carga horária a distância em Projetos Pedagógicos de Curso (PPC) presenciais do IFSC**

Equipe Multidisciplinar de Educação a Distância · NEaD · IFSC Câmpus Florianópolis-Continente
Desenvolvimento: Profs. Rogério Bittencourt e Sabrina Bleicher · INOVALAB

---

## O que é

A Relatoria EaD é a ferramenta que a Equipe Multidisciplinar de EaD usa para analisar os PPCs presenciais que têm carga horária a distância e emitir o parecer do NEaD, previsto na Resolução CEPE/IFSC nº 79/2026 (art. 13, XVII e XIX).

Cada relator analisa o PPC do seu curso item por item, com a lista de verificação de 17 itens, o Guia de preenchimento e a base normativa lado a lado. A equipe acompanha o andamento de todos os cursos num só lugar. A devolutiva vai para o Google Docs, com os apontamentos no próprio texto do PPC.

## Funcionalidades

**Início**
- **Capa:** o app e a Equipe Multidisciplinar em destaque, o resumo do momento (cursos no fluxo, pauta, prazo) e atalhos para cada área.

**Trabalho**
- **Painel:** todos os cursos com tipo, relator, situação do PPC, etapa do fluxo e conclusão sugerida; troca de relator direto na lista; prazos da graduação (contagem até 20/05/2027) com a origem de cada data; pauta da próxima reunião de validação.
- **Análise:** ficha de cada curso, com as abas Identificação, Itens a conferir (17 itens, com orientação, normas e texto-modelo do Guia), Parecer, Devolutiva e Histórico.
- **Pré-análise com IA:** o Claude lê o PPC e sugere situação e observação para cada item. Quem decide é sempre o relator.
- **Devolutiva no Google Docs:** a partir de PPC em Google Docs, DOCX ou PDF, gera um Google Docs novo com os apontamentos em Modo Sugestão. Tudo o que é inserido fica em vermelho: texto novo, trechos marcados e notas `[RELATORIA: …]`. O parecer vai anexado no fim do documento ou em documento separado.
- **Indicadores:** cursos por etapa e por conclusão, itens que mais falham no câmpus, graduação × técnicos, previsto × realizado até o prazo e carga de trabalho por relator.
- **Saídas:** parecer copiado, documento no Claude Docs e Lista de verificação preenchida no Google Sheets.

**Referência**
- **Biblioteca de normas:** normas, decretos, portarias e orientações da equipe, com busca e filtros (origem, aplicação, em vigor ou revogada). Cada ficha mostra a ementa, os artigos-chave, o link no Drive, o que revoga e por qual norma foi revogada, e os itens da lista que fundamenta. Editores incluem, editam, revogam e retiram documentos pela tela; os arquivos no Drive nunca são alterados.
- **Fluxo:** etapas do PPC com EaD e encaminhamento conforme a situação do PPC e o tipo de curso.
- **Manual de uso:** visão geral, papéis, procedimentos passo a passo, os 17 itens explicados com exemplos, regras de conclusão, perguntas frequentes, glossário e histórico de versões.

## Base normativa principal

- Resolução CEPE/IFSC nº 79/2026: Diretrizes para a Educação a Distância no IFSC
- Decreto nº 12.456/2025 e Portarias MEC nº 378, 506, 794 e 795/2025 (graduação)
- Resolução CNE/CP nº 1/2021 e Catálogo Nacional de Cursos Técnicos (técnicos)
- Instrução Normativa IFSC nº 05/2024 (Moodle institucional)
- Referenciais de Qualidade (MEC, 2025) e Instrumento de Avaliação de Cursos de Graduação (INEP)

## Como funciona

A Relatoria EaD é uma página publicada no Claude (claude.ai), compartilhada com a equipe. Os dados ficam no banco da própria página e são vistos por todos com acesso.

- **Visualizador:** consulta.
- **Contribuidor:** analisa cursos.
- **Editor:** também mantém a Biblioteca e os prazos da equipe.

Integrações, pelos conectores da conta de cada pessoa: Google Drive (busca e leitura dos PPCs, criação da devolutiva), Google Sheets (Lista de verificação), Claude Docs (parecer e manual) e Claude (pré-análise e apontamentos).

## Estrutura do repositório

```
relatoria-ead/
├── app/
│   ├── index.html        Código da página publicada no Claude (v1.6.0)
│   └── img/              Imagens usadas pela página
├── assets/               Artes: marca e assinatura da Equipe Multidisciplinar, marca do app
├── docs/
│   └── MANUAL.md         Manual de uso (o mesmo da tela Manual)
├── CHANGELOG.md          Histórico de versões
└── README.md
```

A página usa recursos do Claude (banco compartilhado, conectores Google Drive, Google Sheets e Claude Docs, e chamadas ao Claude). Aberta fora do Claude, ela mostra as telas de referência, mas não carrega cursos, análises nem conectores. Veja `app/README.md`.

## Identidade visual

| Arte | Arquivo |
|---|---|
| <img src="assets/marca-equipe-multidisciplinar.png" width="72" alt=""> | Marca da Equipe Multidisciplinar de EaD: `assets/marca-equipe-multidisciplinar.svg` (e `.png`) |
| <img src="assets/marca-equipe-multidisciplinar-fundo-escuro.png" width="72" alt=""> | Versão para fundo escuro: `assets/marca-equipe-multidisciplinar-fundo-escuro.svg` (e `.png`) |
| <img src="assets/marca-relatoria-ead.png" width="72" alt=""> | Marca do app Relatoria EaD: `assets/marca-relatoria-ead.svg` (e `.png`) |
| <img src="assets/assinatura-equipe-multidisciplinar.png" width="220" alt=""> | Assinatura completa: `assets/assinatura-equipe-multidisciplinar.svg` (e `.png`) |

A marca da equipe é um círculo dividido em quatro partes: as áreas que compõem a equipe. A parte dourada, deslocada, é a parte a distância, que continua fazendo parte do todo.

Cores: marinho `#1D3A52`, ardósia `#36678C`, névoa `#8FB3CC` e ouro `#D3B56E`. Fontes: Source Serif 4 (títulos) e Source Sans 3 (texto).

As marcas do IFSC e do INOVALAB em `app/img/` pertencem às respectivas instituições.

## Versões

Versionamento semântico (MAJOR.MINOR.PATCH). A versão em uso aparece na barra de créditos da página. Detalhes em `CHANGELOG.md`.

| Versão | Data | Mudanças |
|---|---|---|
| 1.6.0 | 10/12/2026 | Capa (Início) com destaque para o app e para a Equipe Multidisciplinar, resumo do momento e atalhos |
| 1.5.4 | 09/12/2026 | Nome do relator sem indicações extras no Painel, na ficha e nos Indicadores |
| 1.5.3 | 09/12/2026 | Relator definido pelo nome digitado, mesmo sem acesso à página |
| 1.5.2 | 09/12/2026 | Trocar, designar ou assumir o relator direto no Painel |
| 1.5.1 | 09/12/2026 | Troca de relator com registro no Histórico |
| 1.5.0 | 09/12/2026 | Aba Devolutiva no Google Docs (Modo Sugestão, tudo em vermelho, parecer anexado ou separado) |
| 1.4.0 | 09/12/2026 | Prazos com origem de cada data e edição das datas da equipe |
| 1.3.0 | 09/12/2026 | Prazos e pauta no Painel, Histórico, Indicadores, Biblioteca de normas, Manual reorganizado |
| 1.2.0 | 09/12/2026 | Menu em dois grupos, referências editáveis, primeira versão do Manual |
| 1.1.x | 09/12/2026 | Identidade visual (marca da Equipe, IFSC e INOVALAB) e versionamento |
| 1.0.0 | 20/10/2026 | Painel, análise dos 17 itens, pré-análise, parecer, planilha, normativas e fluxo |

## Créditos

Desenvolvido pelos Profs. **Rogério Bittencourt** e **Sabrina Bleicher**, no **INOVALAB – Laboratório de Inovação e Mídias Digitais**, Instituto Federal de Santa Catarina, Câmpus Florianópolis-Continente, para a Equipe Multidisciplinar de EaD do NEaD.

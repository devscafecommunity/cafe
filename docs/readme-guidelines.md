# Guia de READMEs — Dev's Café

Este guia define as regras mínimas para o README de qualquer projeto da comunidade
(Dev's Café, Dryad, Cappello Studio, city-must-grow, etc.). O objetivo é simples:
quem chega a um repositório pela primeira vez deve perceber em 10 segundos **o que
é**, **para que serve** e **como experimentar**, e os projetos devem parecer parte
da mesma comunidade.

Usa o [gerador de banners](../tools/banner-generator/index.html) para criar a
imagem de topo e o [template de README](../templates/README.template.md) como
ponto de partida.

## Estrutura obrigatória (por esta ordem)

1. **Banner** — imagem no topo (ver secção "Banner"), 1200×300 ou 1280×640.
2. **Título (H1) + badges** — nome do projeto e badges (licença, build/CI,
   versão, Discord). Ver "Badges".
3. **Tagline** — uma frase curta, em itálico, a dizer o que o projeto faz.
4. **Sobre / Visão geral** — 1–3 parágrafos. Sem jargão interno não explicado.
5. **Funcionalidades** — lista curta (bullets), não um ensaio.
6. **Instalação / Quickstart** — copy-paste que funciona. Testa antes de commitar.
7. **Uso / Exemplos** — pelo menos um exemplo real (código, comando ou screenshot).
8. **Estado / Roadmap** (opcional) — se o projeto está em WIP, diz isso logo no topo.
9. **Como contribuir** — link para `CONTRIBUTING.md` quando existir, senão 2–3
   frases (branch, PR, issues).
10. **Comunidade** — Discord + redes sociais do Dev's Café (bloco fixo, ver template).
11. **Licença** — nome da licença + link para o ficheiro `LICENSE`.

Projetos pequenos (scripts, libs utilitárias) podem comprimir 4–7 num único
parágrafo, mas a ordem mantém-se.

## Regras de estilo

- **Idioma**: escreve na língua natural do projeto (a maioria em PT, projetos
  com ambição internacional — ex. Dryad — em EN). Não misturar os dois no
  mesmo ficheiro.
- **Headings**: usa `##` a partir do título, nunca saltes níveis (`##` → `####`).
- **Blocos de código**: especifica sempre a linguagem (` ```bash `, ` ```ts `, …).
- **Comandos de instalação**: usa `pnpm`, nunca `npm`, nos projetos que o exigem
  (ver instruções da organização).
- **Emojis**: no máximo 1 por heading, nunca dentro de frases a meio do texto.
- **Imagens/GIFs**: guarda em `docs/assets/` ou `.github/assets/`, otimizados
  (< 2 MB cada, usa `pngquant`/`convert -strip` antes de commitar).
- **Links quebrados**: antes de abrir PR, confirma que todos os links internos
  (CONTRIBUTING, LICENSE, docs/) existem no repositório.
- **Sem TODOs esquecidos**: não deixar `TODO: escrever isto` em README publicado.

## Badges

Ordem fixa, da esquerda para a direita (usa [shields.io](https://shields.io)):

1. Licença (`license`)
2. Build / CI (se houver pipeline)
3. Versão / release (se aplicável)
4. Discord — sempre que o projeto pertence à comunidade:

```md
[![Discord](https://img.shields.io/discord/<id>?label=discord&color=AB5287)](https://discord.gg/skwJuprZAP)
```

## Identidade visual

Paleta oficial (ver `assets/` neste repositório):

| Nome          | Hex       | Uso                                  |
|---------------|-----------|---------------------------------------|
| Magenta       | `#AB5287` | Cor primária, destaques, CTAs         |
| Magenta escuro| `#6E2F55` | Gradientes, hover                     |
| Café          | `#52200A` | Acentos "warm", fundos secundários    |
| Navy          | `#0C0728` | Fundos escuros, texto sobre claro     |
| Azul          | `#2647B4` | Tema "espaço"/Lucy, links             |
| Creme         | `#EFE6E0` | Texto sobre fundo escuro              |

Assets com fundo transparente para usar em banners/avatares:
`assets/café_no_back.png` (logo copo de café) e `assets/mascote.png` /
`assets/lucy.png` (mascote "Lucy", astronauta).

## Banner

Todo o projeto deve ter um banner no topo do README (`docs/assets/banner.png`
ou `.github/assets/banner.png`), gerado com a
[ferramenta de banners](../tools/banner-generator/index.html) deste repositório:

1. Abre `tools/banner-generator/index.html` no browser (duplo-clique ou
   `python3 -m http.server` na pasta, se as imagens não carregarem via `file://`).
2. Preenche nome + tagline, escolhe tema e logo/mascote.
3. Descarrega o PNG e commita-o no repositório do projeto (não precisa de
   ficar neste repo `cafe`).
4. Usa no README:

```md
![Banner](./docs/assets/banner.png)
```

## Checklist antes de abrir PR com um README novo

- [ ] Banner gerado com a ferramenta oficial e commitado
- [ ] Badges na ordem definida acima
- [ ] Todas as secções obrigatórias presentes, na ordem certa
- [ ] Comandos de instalação testados localmente
- [ ] Links internos/externos verificados (nenhum 404)
- [ ] Bloco de comunidade (Discord/Twitter) presente
- [ ] Sem `npm` onde devia ser `pnpm`, sem segredos/tokens colados

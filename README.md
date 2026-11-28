# Portfólio — Wander Fernandes

Site estático (HTML + CSS + JS puro, sem build e sem dependências) focado em
projetos de hackathon (NASA Space Apps 2026, SIMPEI 2026) e iniciação
científica na UFOP.

## Estrutura

```
index.html    # versão em português (editar os blocos marcados com TODO)
en.html       # versão em inglês — espelho do index.html
styles.css    # estilos + paleta (variáveis CSS no topo do arquivo)
script.js     # menu mobile, animações de scroll, contadores
assets/       # imagens, PDF do currículo, etc.
```

## Rodar localmente

```bash
python3 -m http.server 8000
```

Depois abra http://localhost:8000

## Publicar no GitHub Pages

1. No GitHub: **Settings → Pages**
2. Em *Source*, escolha **Deploy from a branch**
3. Branch: `main` / pasta: `/ (root)` → **Save**

Em ~1 minuto o site fica no ar em
`https://wandermfernandes.github.io/portifolio/`

## O que preencher

Busque por `TODO` no `index.html` — cada um marca um texto a substituir:

- Hero: descrição pessoal
- Projeto NASA Space Apps: nome, challenge, problema, solução, papel, resultado, stack, links
- Projeto SIMPEI: idem
- Iniciação científica: título, orientador, período, objetivo, metodologia, resultados
- Sobre: parágrafo pessoal
- Contato: e-mail, GitHub, LinkedIn, currículo

## Imagens

Coloque em `assets/` e troque o bloco `card__placeholder` pela tag `img`:

```html
<img src="assets/nasa.jpg" alt="Descrição da imagem">
```

Tamanho recomendado: 1200×800px, comprimidas (use squoosh.app).

## Paleta

Alterada num só lugar — as variáveis no topo de `styles.css`:
`--c-violet`, `--c-blue`, `--c-teal`, `--c-lime`, `--c-amber`, `--c-coral`.

## Cache do navegador

O GitHub Pages serve os arquivos com `cache-control: max-age=600`, então uma
mudança no CSS pode demorar até 10 minutos para aparecer — ou não aparecer até
um *hard refresh* (`Ctrl`/`Cmd` + `Shift` + `R`).

Para evitar isso, `index.html` carrega o CSS e o JS com um número de versão:

```html
<link rel="stylesheet" href="styles.css?v=20261128">
<script src="script.js?v=20261128"></script>
```

**Ao mexer no `styles.css` ou no `script.js`, troque esse número — nos dois
arquivos HTML (`index.html` e `en.html`).**
O navegador trata a nova URL como um arquivo diferente e baixa na hora.

## Duas línguas

O site tem duas páginas independentes que compartilham o mesmo CSS e JS:
`index.html` (português) e `en.html` (inglês). O botão PT/EN no menu troca
entre elas.

**Ao editar o conteúdo, lembre de aplicar a mudança nos dois arquivos** — não
há tradução automática, são dois HTMLs de verdade.

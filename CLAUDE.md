# BK Eventos — site provisório

Página única "Em breve" do BK Eventos, para reservar o endereço bkeventos.com.br enquanto a plataforma completa (repositório `bkservicoss/bkeventos-app`) não vai ao ar.

Projeto privado da BK Serviços & Sistemas.

## Como o dono trabalha

- Não instala nada no computador. Tudo roda na nuvem: GitHub Actions publica no GitHub Pages.
- Fala português do Brasil: respostas, README, commits, textos do site e comentários em português.
- Prefere passo a passo curto, com o caminho exato dos menus.
- Decisões a ajustar: perguntar em checklist com opções clicáveis.
- Nunca afirmar em materiais para clientes que a BK é MEI.
- Textos públicos falam como equipe da BK, nunca como uma pessoa só.

## Mapa

| Caminho | O que é |
|---|---|
| `index.html` | A página inteira (HTML + CSS no mesmo arquivo) |
| `assets/` | Logo, ícone, favicon e imagem da prévia do link (`og-bk-eventos.png`, 1200×630) |
| `assets/telas/` | Telas reais da plataforma (bkeventos-app, modo demonstração) usadas na vitrine |
| `docs/` | Imagens usadas no README |
| `.github/workflows/pages.yml` | Publica no GitHub Pages |

## Como publicar

- `.github/workflows/pages.yml` roda a cada envio para a `main` que mexa em `index.html`, `assets/**` ou no próprio workflow (ou manualmente em Actions → Run workflow).
- Só `index.html`, `assets/`, `.nojekyll` e `CNAME` (se existir) vão para o site.
- Endereço atual: `https://bkservicoss.github.io/bkeventos/`. Com o domínio registrado, criar `CNAME` com `bkeventos.com.br` e trocar `og:url`/`og:image` no `index.html`.

## Regras

- Layout segue o modelo **Ana Helena** (pseudônimo do modelo; estrutura de seções no estilo de site de gestão de eventos). Usar só a estrutura: nunca copiar textos, clientes, números ou preços do site de referência.
- Planos sem preço até o lançamento ("Valores no lançamento"); não inventar números, clientes ou depoimentos.

- Todo site da BK tem, na barra superior, o link para a BK Serviços (bkservicoss.com.br). Não remover.
- Manter a prévia do link para WhatsApp (tags `og:` com título, texto e imagem). Se mudar o texto da página, revisar as tags.
- Caminhos relativos (`assets/...`), porque o site roda em subpasta no GitHub Pages.
- Site estático: sem coletar dados de visitantes sem combinar antes (LGPD).

## Segurança

- Nunca versionar tokens, chaves, senhas ou `.env` (nem no README, nem neste arquivo).
- Se o dono colar um token no chat: não usar, não repetir, orientar a gerar outro e salvar direto nos Secrets.

## Identidade visual

- Logo: `assets/logo-bk-eventos.svg`; ícone: `assets/icone.svg` (pino laranja com barraca, sobre mapa verde, estilo ícone brilhante).
- Laranja `#f57c00`, verde `#16822f`, fonte Montserrat.

## README

Seguir o padrão dos repositórios da BK Serviços: logo centralizada, frase de apresentação em negrito, linha de tecnologia, selos nas cores da marca, Sumário numerado, tabelas, estrutura do repositório em árvore, segurança, pendências com `- [ ]` e rodapé `Projeto privado · BK Serviços &amp; Sistemas`. Toda mudança no repositório entra no README no mesmo trabalho.

## Repositórios novos

Sempre que o dono criar um repositório novo, perguntar se ele quer criar o `CLAUDE.md`.

## Decisões já tomadas

- Os sites do BK Eventos **não** entram no BK Serviços HUB.
- A plataforma completa fica em `bkservicoss/bkeventos-app`; quando ela for ao ar, o domínio passa a apontar para ela.

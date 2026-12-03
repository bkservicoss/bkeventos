<p align="center"><img src="assets/logo-bk-eventos.svg" alt="BK Eventos" width="380"></p>

<p align="center"><strong>Site provisório (rascunho) do BK Eventos, para já reservar o endereço bkeventos.com.br enquanto a plataforma fica pronta.</strong></p>

<p align="center">HTML + CSS · GitHub Pages</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-rascunho-f57c00" alt="status">
  <img src="https://img.shields.io/badge/plataforma-site%20est%C3%A1tico-16822f" alt="plataforma">
  <img src="https://img.shields.io/badge/hospedagem-GitHub%20Pages-16822f" alt="hospedagem">
  <img src="https://img.shields.io/badge/uso-privado-f57c00" alt="uso privado">
</p>

---

## Sumário

1. [Visão geral](#1-visão-geral)
2. [Estado do projeto](#2-estado-do-projeto)
3. [Como publicar](#3-como-publicar)
4. [Domínio bkeventos.com.br](#4-domínio-bkeventoscombr)
5. [Estrutura do repositório](#5-estrutura-do-repositório)
6. [Segurança](#6-segurança)
7. [Pendências](#7-pendências)

---

## 1. Visão geral

| Item | Descrição |
|---|---|
| O que é | Página única "Em breve" do BK Eventos |
| Modelo de layout | **Ana Helena** — estrutura de seções no estilo de site de gestão de eventos (só o layout; textos e dados são do BK Eventos) |
| Para quê | Reservar e ocupar o endereço do produto antes do lançamento |
| Plataforma completa | Fica no repositório `bkservicoss/bkeventos-app` (Next.js + Supabase) |
| Barra superior | Link de volta para a BK Serviços (bkservicoss.com.br) |
| Prévia no WhatsApp | Título, texto e imagem próprios (`assets/og-bk-eventos.png`) |

<p align="center"><img src="docs/tela-rascunho.png" alt="Site provisório do BK Eventos" width="700"></p>

**Seções do modelo Ana Helena:** barra BK → cabeçalho com menu (Soluções em painel suspenso, Segmentos, Planos, Sobre a BK) → hero com selo, título, botões e vitrine do painel + celular → grade de 8 recursos (arrastável no celular) → ecossistema → faixa de chamada → segmentos → perfis (organização, participante, expositor) → implantação com a equipe BK → planos (valores no lançamento) → chamada final → rodapé em colunas.

## 2. Estado do projeto

| Parte | Situação |
|---|---|
| Página "Em breve" no modelo Ana Helena (computador e celular) | ✅ Pronta |
| Prévia do link para WhatsApp e redes | ✅ Pronta |
| Publicação automática no GitHub Pages | ✅ Workflow pronto (ativar o Pages uma vez) |
| Domínio próprio | ⏳ Aguardando registro |

## 3. Como publicar

1. No GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
2. Em **Actions → Publicar site no GitHub Pages → Run workflow** (ou faça qualquer envio para a `main`).
3. O site fica em `https://bkservicoss.github.io/bkeventos/`.

O workflow só roda quando mudam `index.html`, `assets/` ou o próprio workflow.

## 4. Domínio bkeventos.com.br

Depois de registrar o domínio no Registro.br:

1. Crie na raiz do repositório um arquivo `CNAME` contendo só `bkeventos.com.br`.
2. No Registro.br, em **DNS → Editar zona**, aponte o domínio para o GitHub Pages (registros A: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`; e `www` como CNAME para `bkservicoss.github.io`).
3. Em **Settings → Pages**, preencha **Custom domain** e marque **Enforce HTTPS**.
4. Troque, no `index.html`, os endereços `og:url` e `og:image` para `https://bkeventos.com.br/...`.

Quando a plataforma completa (`bkeventos-app`) for ao ar, o domínio passa a apontar para ela.

## 5. Estrutura do repositório

```
bkeventos/
├── CLAUDE.md                       instruções do projeto para o Claude
├── README.md
├── index.html                      página "Em breve"
├── .nojekyll                       publica os arquivos como estão
├── assets/
│   ├── logo-bk-eventos.svg         logo horizontal
│   ├── icone.svg                   ícone do app
│   ├── favicon.png / apple-touch-icon.png
│   ├── og-bk-eventos.png           imagem da prévia do link (1200×630)
│   └── telas/                      telas reais da plataforma usadas na vitrine
├── docs/tela-rascunho.png          imagem para este README
└── .github/workflows/pages.yml     publica no GitHub Pages
```

## 6. Segurança

| Item | Como está |
|---|---|
| Segredos | Nenhum: o site é estático e não usa chaves |
| Dados de visitantes | Não coleta nenhum dado |

## 7. Pendências

- [ ] Ativar o GitHub Pages (Settings → Pages → Source: GitHub Actions)
- [ ] Registrar bkeventos.com.br e configurar o DNS
- [ ] Trocar os links de prévia (`og:url` e `og:image`) para o domínio próprio
- [ ] Formulário "avise-me" ou botão de WhatsApp da equipe comercial
- [ ] Prévia do link editável pela Área da Equipe (Comunicação), quando o site for para a plataforma completa

---

<p align="center"><sub>Projeto privado · BK Serviços &amp; Sistemas</sub></p>

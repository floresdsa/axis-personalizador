# Axis Studio

Produto público da **Axis** (startup do usuário), derivado do Personalizador 3D interno da DSA Engenharia.
Ferramenta web (um único `index.html`, Three.js r160 + Fabric 5.3) para personalizar produtos em 3D (camiseta, moletom, boné, .glb importado).

## Visão do produto
- SaaS público para personalizar produtos em 3D, com um **catálogo de personalização repleto de opções** (vestuário, brindes, acessórios, embalagens etc.), indo bem além dos 7 modelos herdados.
- Mercado: começar na Europa, a partir de Portugal. Cobrança em **euro (EUR)**.
- Modelo de cobrança: **sistema de créditos** (detalhes a definir, ver ROADMAP.md).
- Precisa de diferenciação clara da concorrência (estudo de mercado e faixa de preços ainda pendentes).
- Próxima fase: **testes à quente** (beta com usuários reais) antes de cobrar.

## Quem é o usuário
- Fundador(a) da Axis. Não é programador(a) de formação, mas aprende rápido; também cuida de marketing, artes e design.
- Explicar decisões técnicas de forma simples, com recomendação clara em vez de lista de opções.

## Regra de ouro
- Este repo é **independente** do `floresdsa/personalizador` (versão DSA). Nunca alterar, publicar ou subir nada no repo, OneDrive ou Artifact da DSA a partir daqui.
- Nada de marca, cores, tenant Microsoft, SharePoint ou dados da DSA neste app.
- Correções úteis feitas na versão DSA podem ser trazidas para cá manualmente, nunca o contrário.

## Como falar com o usuário
- Português, curto e direto. Odeia texto longo.
- Pronome neutro (eles/elus) ao se referir à pessoa.
- Não colocar ID de modelo de IA em commits ou arquivos.

## Marca Axis
- Logos em `marca/`: `axis-positivo.png` (fundo claro) e `axis-negativo.png` (fundo escuro). Originais no OneDrive do usuário em `_Axis Soluções`.
- Cores do logo: cinza grafite `#373435` e amarelo `#F9CB35`.
- **Guia oficial: `marca/IDENTIDADE.md`** (cores, fontes, logo, tom de voz). Seguir sempre. Ignorar qualquer identidade roxa/pêssego/Poppins: não é do Axis Studio.
- Nome da ferramenta: **Axis Studio** (decidido em 2026-12-03).

## Arquivos
- `index.html`: o app inteiro. Versão própria no `<span class="ver">vNN</span>`, começando em **v1** (não segue a numeração da DSA); subir 1 a cada entrega.
- `models/*.js`: modelos 3D embutidos.
- `manifest.webmanifest`, `icon-*.png`: PWA com nome e ícone Axis Studio.
- `LOGOS` no index.html: logo Axis vetorizado (principal, horizontal, símbolo, letras), usado só na interface (menu, login, ícone, vídeo). Cores: `#373435` e `#F9CB35`.
- `ROADMAP.md`: plano do produto e decisões tomadas. Atualizar sempre que algo for decidido.
- **Login**: tela própria (e-mail/senha, criar conta, Google, Apple, Microsoft). Ainda sem servidor: objeto `AUTH` no index.html com `ready:false`, botões avisam que chega no beta e o app salva só no navegador. Ligar o provedor na etapa de hospedagem preenchendo `AUTH` e chamando `setUser()`.
- Funções de nuvem herdadas (`g`, `base`, `listVis`, `putFile`) ainda falam a língua do Graph e ficam inativas; trocar pela API da Axis.

## Funcionalidades herdadas (v44 DSA)
- Menu lateral com seções recolhíveis: Vestuário, Outros modelos (importar .glb), **Meus projetos** (Ver todos, Rascunhos, Salvos, Excluídos 24 h) e **Modelos web** (projetos publicados pela comunidade).
- Sem modelos prontos (Corporativo/Esportivo etc.), sem paletas fixas, sem logos e frases de exemplo: removidos de propósito.
- Removidos de propósito (não recriar): Brindes, aba Estilos (paleta automática e fundos), resumo das áreas, abrir ficha técnica, botão Mockup do topo, dicas e textos explicativos informais.
- Exportar: Imagens PNG (arte 300 dpi + mockup juntos), SVG, Modelo 3D GLB, Vídeo, Folha PDF, Ficha JSON, ZIP.
- Fontes da interface: Montserrat (títulos) + Inter. Nada de Zalando Sans Expanded ou IBM Plex Mono (eram da DSA).
- Textos da interface: curtos e objetivos, só o necessário.
- Aba Logo > Padrão de teste: `testSvg()` gera grade de bolinhas (amarelas a cada 8, bolinha vermelha = canto superior esquerdo). "Quadrado" e "Cobrir área". Usar para validar todo modelo novo (frente, costas, lado).
- Exportar (modal próprio), vídeo cinematográfico (tema claro/escuro, preview, trava a interface).
- Camiseta/moletom: `remapWrap` refaz o UV para a estampa contornar a peça; cordões do moletom sem estampa.

## Publicar
- Por enquanto: commit + push na branch `main` deste repo. Hospedagem definitiva na Europa (Portugal) a definir.

## Testes
Playwright com Chromium pré-instalado (`require('playwright')`, args `--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader`). Servir o html por rota fake e expor funções internas trocando `window.__ready=true` por `window.__ready=true;window.__T={...}` antes de carregar.

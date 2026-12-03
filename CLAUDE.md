# Personalizador 3D - Axis

Produto público da **Axis** (startup do usuário), derivado do Personalizador 3D interno da DSA Engenharia.
Ferramenta web (um único `index.html`, Three.js r160 + Fabric 5.3) para personalizar produtos em 3D (camiseta, moletom, boné, caneca, ecobag, mochila, porta-copos, .glb importado).

## Regra de ouro
- Este repo é **independente** do `floresdsa/personalizador` (versão DSA). Nunca alterar, publicar ou subir nada no repo, OneDrive ou Artifact da DSA a partir daqui.
- Nada de marca, cores, tenant Microsoft, SharePoint ou dados da DSA neste app.

## Como falar com o usuário
- Português, curto e direto. Odeia texto longo.
- Pronome neutro (eles/elus) ao se referir à pessoa.
- Não colocar ID de modelo de IA em commits ou arquivos.

## Marca Axis
- Logos em `marca/`: `axis-positivo.png` (fundo claro) e `axis-negativo.png` (fundo escuro). Originais no OneDrive do usuário em `_Axis Soluções`.
- Cores do logo: cinza grafite `#373435` e amarelo `#F9CB35`.
- Nome da ferramenta: **a definir** (ver ROADMAP.md).

## Arquivos
- `index.html`: o app inteiro. Versão no `<span class="ver">vNN</span>`; subir 1 a cada entrega. Começou da v44 da DSA.
- `models/*.js`: modelos 3D embutidos.
- `manifest.webmanifest`, `icon-*.png`: PWA (ainda com ícone/nome antigos, trocar).
- `ROADMAP.md`: plano do produto e decisões tomadas. Atualizar sempre que algo for decidido.
- **Sem `config.json`**: o login Microsoft/SharePoint era da DSA. Sem ele o app salva só no navegador (localStorage). O login próprio será definido na etapa de hospedagem.

## Funcionalidades herdadas (v44 DSA)
- Menu lateral com seções recolhíveis: Vestuário, Brindes, Outros modelos (importar .glb), Projetos.
- Projetos: Biblioteca, Rascunhos (autosave), Salvos, Públicos, Excluídos 24 h (IndexedDB).
- Exportar (modal próprio), vídeo cinematográfico (tema claro/escuro, preview, trava a interface).
- Camiseta/moletom: `remapWrap` refaz o UV para a estampa contornar a peça; cordões do moletom sem estampa.
- Código de login MSAL/Graph ainda existe no index.html, mas fica inativo sem config.json. Remover/substituir quando houver o login novo.

## Publicar
- Por enquanto: commit + push na branch `main` deste repo. Hospedagem definitiva na Europa (Portugal) a definir.

## Testes
Playwright com Chromium pré-instalado (`require('playwright')`, args `--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader`). Servir o html por rota fake e expor funções internas trocando `window.__ready=true` por `window.__ready=true;window.__T={...}` antes de carregar.

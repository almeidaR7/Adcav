# ADCAV — Site Institucional (Assembleia de Deus Casa Verde)

Landing page única, em HTML/CSS/JS puro (sem build, sem framework), pronta para publicar.

## Estrutura

```
/
├── index.html
├── style.css
├── script.js
├── README.md
└── /assets
    ├── /images   → fotos reais da igreja (substituir os placeholders do Unsplash)
    ├── /icons    → ícones extras, se precisar
    └── /logo     → logo.png e favicon.png da ADCAV
```

## Como publicar

Não precisa de servidor nem build. Basta subir os 3 arquivos (`index.html`, `style.css`, `script.js`) e a pasta `/assets` para qualquer hospedagem (Hostgator, Vercel, Netlify, GitHub Pages etc.) mantendo os nomes e caminhos.

## O que trocar primeiro (prioridade alta)

1. **Fotos**: todas as imagens hoje usam Unsplash como placeholder. Troque pelos arquivos reais da igreja (Instagram @adcasaverde) em `/assets/images` e atualize os `src` no `index.html`.
2. **Logo**: coloque `logo.png` e `favicon.png` em `/assets/logo` e ajuste o `<link rel="icon">` e o `og:image` no `<head>`.
3. **Horários dos cultos**: seção `<!-- CULTOS / HORÁRIOS -->` no `index.html` — cada `.ticket` é um card fácil de editar.
4. **Números da igreja**: seção `.stats`, atributo `data-count` em cada `<span class="stat-number">`.
5. **WhatsApp**: troque o número no botão flutuante (`href="https://wa.me/55..."`).
6. **Formulário de contato**: hoje é uma simulação (em `script.js`). Para funcionar de verdade, integre com um serviço como Formspree, EmailJS ou um backend próprio.
7. **Mapa**: o `iframe` de localização já aponta para o endereço real (Rua Valdemar Martins, 557 — Casa Verde).

## Modo escuro

O CSS já inclui um esquema de cores para `body.dark`. Para habilitar um botão de alternância, basta adicionar um `<button>` no navbar que faça `document.body.classList.toggle('dark')`.

## Bibliotecas usadas (via CDN)

- Google Fonts — Playfair Display / Cormorant Garamond / Inter
- Font Awesome 6
- AOS (Animate on Scroll)
- Swiper (carrossel de depoimentos)

## Melhorias futuras sugeridas

- **Painel administrativo** simples (headless CMS como Sanity, Strapi, ou até Google Sheets via API) para o time da igreja atualizar horários, eventos e avisos sem mexer no código.
- **Transmissão ao vivo**: embutir o player do YouTube ao vivo na seção de vídeo nos dias de culto.
- **Pedidos de oração**: formulário dedicado, com opção de manter em sigilo, enviando para um canal interno da equipe pastoral.
- **Agenda de eventos**: seção com eventos especiais (congressos, casamentos coletivos, ação social) e opção de inscrição.
- **Área de estudos bíblicos**: biblioteca de estudos em PDF ou vídeo, organizada por tema/série.
- **Integração com WhatsApp para visitantes**: fluxo automatizado (ex: WhatsApp Business API) que envia boas-vindas e informações de como chegar assim que alguém preencher "Planejar minha visita".
- **Acessibilidade em Libras**: vídeos com intérprete ou legendas nos cultos.

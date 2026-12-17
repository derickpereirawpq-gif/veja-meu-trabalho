# Maison Áurea | Site de salão de beleza

Site de apresentação de um salão de beleza em preto, dourado e nude, com cena 3D (Three.js) na abertura: uma plataforma giratória com tesoura profissional, secador, chapinha e modelador de cachos.

## O que tem

- Hero com animação 3D em tempo real (plataforma girando, objetos flutuando, luz, sombras e reflexos)
- 7 categorias de serviços, cada uma com carrossel de 6 itens (setas e arrastar no celular)
- Seção Sobre, com equipe e diferenciais
- Antes e depois com controle deslizante
- Google Maps embutido e botão de rota
- Botão flutuante do WhatsApp com mensagem automática
- Rodapé completo e layout responsivo

## Como personalizar

Abra o `index.html` e edite o bloco `CFG` no começo do script:

```js
const CFG = {
  whats: "5511999999999",                 // DDI + DDD + número, sem símbolos
  endereco: "Rua Exemplo, 123, Cidade, UF",
  tel: "(11) 99999-9999",
  insta: "https://instagram.com/seusalao"
};
```

WhatsApp, mapa, rota e rodapé se atualizam sozinhos. Troque também o nome "Maison Áurea" e os nomes da equipe no HTML.

### Colocar fotos reais

Os slides dos carrosséis e o antes e depois usam composições de cor. Para usar fotos, coloque os arquivos em uma pasta `img/` e, em cada slide, adicione `background-image:url(img/arquivo.jpg)` no estilo. Use imagens em WebP e com no máximo 1200 px de largura para carregar rápido.

## Rodar localmente

Não precisa instalar nada. Abra o `index.html` no navegador, ou rode:

```bash
npx serve .
```

## Publicar no GitHub

```bash
git init
git add .
git commit -m "Site Maison Áurea"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/maison-aurea.git
git push -u origin main
```

## Publicar na Vercel

1. Acesse [vercel.com](https://vercel.com) e entre com sua conta do GitHub.
2. Clique em **Add New… → Project** e escolha o repositório `maison-aurea`.
3. Em **Framework Preset**, deixe **Other**. Não precisa de build command nem de output directory.
4. Clique em **Deploy**.

Cada `git push` na branch `main` gera um novo deploy automaticamente. Para usar domínio próprio, vá em **Settings → Domains** no projeto da Vercel.

## Tecnologias

HTML, CSS e JavaScript puros, Three.js (via CDN) e Google Fonts (Cormorant Garamond e Jost).

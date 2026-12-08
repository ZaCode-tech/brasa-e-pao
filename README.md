# Brasa & Pão — Hamburgueria Artesanal

Site de vendas da hamburgueria artesanal **Brasa & Pão**, no Centro de Nova Iguaçu/RJ. Página única, rápida, com carrinho, checkout e pagamento Pix de verdade — feita para converter visita em pedido.

**Site:** https://zacode-tech.github.io/brasa-e-pao/

## O que tem no site

- **Hero** em tela cheia com foto dramática, título gigante e selo de funcionamento
- **Cardápio** com 6 itens e preços — botão "Adicionar" joga direto no carrinho
- **Combos** (Solo, Brasa e Casal) com preço fechado
- **Carrinho** em gaveta lateral: quantidades, remover, subtotal, taxa de entrega (grátis a partir de R$ 60) e total; fica salvo no navegador
- **Checkout** com nome, e-mail, WhatsApp, endereço de entrega e observação, com validação
- **Pix real**: QR Code e código copia-e-cola (payload EMV/BR Code gerado no cliente, com CRC16 e txid único por pedido) apontando para a chave da loja
- **Tela de confirmação** com número do pedido e próximos passos
- **Nossa história**, depoimentos, localização com mapa e horários (destaque automático do dia atual)
- **Botão flutuante de WhatsApp** em todas as telas

## Fluxo do pedido

1. Cliente monta o carrinho e preenche o checkout.
2. O site gera o Pix com o valor total e um `txid` único (ex.: `BRASAMXFCKIEQ`).
3. Ao confirmar, o pedido é enviado para o backend configurado em `PEDIDOS_ENDPOINT` (constante no topo do script de vendas, no `index.html`) via POST JSON — backend em Google Apps Script que registra a venda e envia o comprovante em PDF por e-mail após a confirmação do pagamento.
4. Enquanto o endpoint estiver vazio, o pedido cai no WhatsApp da loja com o resumo completo e o número do pedido, e o cliente envia o comprovante por lá.

Para ativar o backend, basta colar a URL do Apps Script publicado em `const PEDIDOS_ENDPOINT = "...";`.

## SEO

- Título e meta description otimizados para busca local ("hamburgueria artesanal Nova Iguaçu", delivery)
- URL canônica, Open Graph e Twitter Card completos
- Dados estruturados schema.org `FastFoodRestaurant` (endereço, geo, horários, faixa de preço, telefone, formas de pagamento)
- `sitemap.xml` e `robots.txt` na raiz, prontos para o Google Search Console

## Tecnologia

- HTML, CSS e JavaScript em um único `index.html` (sem build, sem dependências locais)
- [GSAP](https://gsap.com) + ScrollTrigger (animações de rolagem, parallax, contadores) e [Lenis](https://lenis.darkroom.engineering) (rolagem suave)
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) para o QR Code do Pix
- Fontes Anton, Archivo e Instrument Serif (Google Fonts); fotos do [Unsplash](https://unsplash.com)
- Mobile-first, sem rolagem lateral, com respeito a `prefers-reduced-motion`

## Como publicar

Sirva os arquivos em qualquer hospedagem estática (GitHub Pages, Netlify, Vercel). Não há etapa de build. Se o domínio mudar, atualize a URL canônica no `index.html`, no `sitemap.xml` e no `robots.txt`.

## Para adaptar a um negócio real

Troque a chave Pix, o WhatsApp, o endereço, os horários e os preços — tudo fica nas constantes `LOJA` e `PEDIDOS_ENDPOINT` no script de vendas e nos textos das seções do `index.html`.

# Baita Brasa · cardápio digital

Cardápio online da Baita Brasa, hamburgueria artesanal, com pedido pelo WhatsApp.

Site: https://uplinkcreative.github.io/baita-brasa/

O cliente escolhe burgers, combos, porções e bebidas, monta a comanda, informa pagamento e endereço, e o pedido completo é enviado ao WhatsApp da casa.

## Onde mudar cada coisa (tudo em `index.html`)

- **Número do WhatsApp:** `const WHATS='555199351592';` (só dígitos: 55 + DDD + número).
- **Burgers e preços:** listas `classicos` e `especiais`.
- **Adicionais:** lista `ADD`.
- **Combos:** objetos `M['combo-...']`, `M['baita-dupla']`, `M['super-combo']` (preços no script) e os cards no HTML da seção `#combos`.
- **Porções, molhos e bebidas:** listas `porcoes`, `molhos` e `drinks`.

As fotos ficam na pasta `img/`.

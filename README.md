# 1fiicoin — Moeda Paralela

Token meme/de comunidade nascido na brincadeira do grupo Investidores de FIIs.
Não é investimento, não promete rendimento e não serve para fugir de imposto:
renda recebida em qualquer moeda continua tributável em reais.

## Publicada na testnet ✅ (17/12/2026)
- **Rede:** Solana Devnet (testnet — sem valor real)
- **Nome / símbolo:** 1fiicoin / 1FII
- **Endereço da moeda (mint):** `5XjWbXfXg7QDgTigQMZeA5Nr8j49dkwbvY1caVyXAxbv`
- **Explorador:** https://explorer.solana.com/address/5XjWbXfXg7QDgTigQMZeA5Nr8j49dkwbvY1caVyXAxbv?cluster=devnet
- **Supply total fixo:** 21.000.000 (6 casas decimais)
- **Mint authority:** revogada — ninguém cunha mais
- **Freeze authority:** nenhuma
- **Taxa de transferência:** 0%
- O supply está na carteira devnet do projeto; para passar ao Jose, basta ele
  informar o **endereço público Solana** da carteira dele (nunca a seed).

## Arquivos
- `deploy-devnet.js` — script de deploy na Solana Devnet (idempotente)
- `deployment.json` — dados públicos da publicação
- `site/index.html` + `site/coin.webp` — página oficial pronta para hospedar
- `token.json` — dados do token
- `contracts/OneFiiCoin.sol` — ERC-20 de referência (não foi o usado)

## Próximos passos (só se o Jose pedir)
1. Hospedar o site (GitHub Pages/Cloudflare Pages/Netlify) e gravar a URL na
   metadata da moeda.
2. Transferir o supply para a carteira do Jose.
3. Rede real: NÃO autorizada ainda. Exigiria taxa de rede real e o token
   continuaria sem valor garantido.

## Segurança
- Nunca compartilhar frase-semente (seed) nem chave privada com ninguém.
- Conferir sempre rede e endereço antes de qualquer envio.

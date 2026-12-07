# /minerador

Skill para o [Claude Code](https://claude.com/claude-code) que encontra ofertas escaladas, ou seja, as que estão vendendo muito agora, e mostra uma lista pronta para você analisar. Serve para infoproduto e para produto físico.

Ela trabalha de dois jeitos:

| Método | Como encontra a oferta |
|--------|------------------------|
| [A] Reclame Aqui | Lê as reclamações feitas contra gateways de pagamento brasileiros. Produto com muita reclamação costuma ser produto com muita venda. |
| [B] Biblioteca de Anúncios (Meta) | Coleta os anúncios ativos dos termos que você escolher, agrupa por anunciante e conta quantos anúncios usam o mesmo criativo. Também lê preço e gateway na página da oferta. |

Na Biblioteca, o resultado vem em levas de 20 ofertas, ordenadas pelo criativo mais repetido, com uma marcação para cada uma:

- 🔥 quente: vários anúncios novos nos últimos 14 dias, e alguns já passaram de 7 dias ativos.
- 🟡 morno: tem sinal de venda, mas ainda falta confirmar.
- ⚠ risco: depende de marca, personagem ou obra de terceiros, de um especialista, de uma data, ou faz promessa de saúde.

Cada oferta mostra o ticket (baixo, médio ou alto), o tipo (info ou físico), a fase (teste, subindo ou consolidada) e o link do anúncio na Biblioteca.

## Requisitos

- Claude Code instalado
- Python 3
- Node.js (para o `dev-browser`, o navegador automático que faz a coleta sem abrir janela)
- Microsoft Edge, só para o método Reclame Aqui no Windows

No primeiro uso, a skill confere o que falta e instala o `dev-browser` para você.

## Instalação

No macOS ou no Linux:

```bash
git clone https://github.com/rafaelcarvalhoecom/minerador.git ~/.claude/skills/minerador
```

No Windows (PowerShell):

```powershell
git clone https://github.com/rafaelcarvalhoecom/minerador.git "$HOME\.claude\skills\minerador"
```

Depois, abra o Claude Code e digite:

```text
/minerador
```

Escolha `[A]` para o Reclame Aqui ou `[B]` para a Biblioteca de Anúncios.

## Usar os scripts direto no terminal

Reclame Aqui, com todos os gateways ou só alguns:

```bash
python minerador-reclameaqui.py
python minerador-reclameaqui.py cakto,kirvano 10 15
```

Gateways cobertos: Monetizze, Kirvano, Cakto, PerfectPay, Braip, Greenn, Pepper, Ticto, Doppus, Lastlink, Digital Manager Guru, Yampi, GGCheckout e Eduzz.

Biblioteca de Anúncios, com os termos separados por vírgula:

```bash
python minerador-biblioteca.py "mega pack,kit completo" minha-busca
python minerador-biblioteca.py "mega pack" minha-busca --pais BR
```

Por padrão, a busca é no mundo todo. Use `--pais BR` (ou `US`, `PT`, `MX`...) para um país só.

## Onde ficam os resultados

Na pasta `mineracao/`, dentro da pasta em que você abriu o Claude Code. A pasta é criada na primeira mineração.

## Antes de usar

- A skill só lê dados públicos (anúncios ativos e reclamações publicadas). Use com bom senso e respeite os termos de uso de cada site.
- Muito anúncio ou muita reclamação é um sinal de venda, não uma garantia. Confira a oferta antes de investir.

## Créditos

Este projeto é baseado na skill [Escala](https://github.com/gabbeyuri/escala), criada pela YM MKT: Yuri MKT ([@yuri.mkt7](https://instagram.com/yuri.mkt7)) e Miguel MKT ([@miguelmkt8](https://instagram.com/miguelmkt8)), sob licença MIT.

Esta versão tem só a mineração e uma Biblioteca de Anúncios diferente da original: busca no mundo todo por padrão, ranking pelo criativo mais repetido, classificação de ticket e de tipo de produto e a fase de cada oferta.

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).

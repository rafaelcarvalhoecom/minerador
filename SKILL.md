---
name: minerador
description: Minerador de ofertas escaladas. Encontra ofertas que estao vendendo muito (infoproduto ou produto fisico) pelo volume de reclamacoes no Reclame Aqui ou pelos anuncios repetidos na Biblioteca de Anuncios da Meta. Rodar quando o usuario digitar /minerador.
allowed-tools: [Read, Write, Glob, Grep, Bash, AskUserQuestion]
---

# Minerador de Ofertas

Encontra ofertas escaladas (as que estao vendendo muito) e mostra uma lista pronta pra analisar, direto no Claude Code.

Baseado na skill Escala, da YM MKT (Yuri MKT e Miguel MKT), licenca MIT. Esta versao traz so a mineracao, com melhorias na Biblioteca de Anuncios.

## Ao iniciar

REGRA ABSOLUTA: assim que o usuario digitar `/minerador`, a PRIMEIRA e UNICA coisa a fazer e imprimir o menu abaixo. NAO rodar nenhuma ferramenta antes (nada de Bash, Glob, Read, ls, verificar pastas). Sem texto antes, sem texto depois. So usar ferramentas DEPOIS que o usuario escolher.

```
============================================
   MINERADOR DE OFERTAS
============================================

Metodo:
  [A] Reclame Aqui (gratis, gateways BR)
  [B] Biblioteca de Anuncios (Meta)

Qual metodo?
```

Aguardar a resposta e seguir o metodo escolhido. Quando a mineracao terminar, perguntar se quer minerar de novo ou sair.

### Objetivo
Encontrar ofertas que estao vendendo muito (escaladas), de infoproduto ou produto fisico: pelo volume de reclamacoes (Reclame Aqui) ou pelo volume de anuncios ativos usando o mesmo criativo (Biblioteca de Anuncios).

---

### Checagem de primeiro uso (vale pro [A] e pro [B])

A mineracao roda em SEGUNDO PLANO pelo **dev-browser** (navegador automatico, sem abrir janela). Na primeira vez que o usuario entrar no [A] ou no [B], ANTES de minerar, conferir sem mostrar comando nenhum, so o resultado:

1. **Python:** `python --version`
2. **Node/npm:** `npm --version`
3. **dev-browser (programa):** `dev-browser --help` (no Windows tambem vale existir `%APPDATA%\npm\dev-browser.cmd`)
4. **Skill dev-browser:** existe `~/.claude/skills/dev-browser/SKILL.md`
5. **Edge** (so pro [A] Reclame Aqui): existe `C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe`

Se faltar o dev-browser (programa ou skill), mostrar ANTES de qualquer coisa:

```
PRIMEIRO USO, PRECISA DO DEV-BROWSER
=======================================

A mineracao roda em segundo plano
com a skill dev-browser: um navegador
automatico que entra na Biblioteca de Anuncios
e no Reclame Aqui pra voce, sem abrir janela
e sem travar seu computador.

Ela ainda nao ta instalada aqui.

  Python        [OK]
  Node/npm      [OK]
  dev-browser   [FALTA]

[I] Instalar agora (leva ~2 min)
[0] Voltar ao menu
```

Se [I], instalar nesta ordem e mostrar o progresso:
1. Se faltar Node: mandar instalar em nodejs.org (versao LTS), fechar e reabrir o Claude Code, e rodar /minerador de novo. Parar aqui.
2. Se faltar Python: mandar instalar em python.org marcando "Add Python to PATH", fechar e reabrir o Claude Code. Parar aqui.
3. `npm install -g dev-browser`
4. `dev-browser install` (baixa o navegador que roda em segundo plano)
5. Criar a skill dev-browser em `~/.claude/skills/dev-browser/SKILL.md` com este conteudo exato:

```markdown
---
name: dev-browser
description: Browser automation with persistent page state. Use when users ask to navigate websites, fill forms, take screenshots, extract web data, test web apps, or automate browser workflows. Trigger phrases include "go to [url]", "click on", "fill out the form", "take a screenshot", "scrape", "automate", "test the website", "log into", or any browser interaction request.
---

# Dev Browser

A CLI for controlling browsers with sandboxed JavaScript scripts.

## Installation

    npm install -g dev-browser
    dev-browser install

## Usage

Run `dev-browser --help` to learn more.
```

6. Testar: rodar `dev-browser --headless --timeout 60` com um script que abre `https://www.facebook.com/ads/library/` e imprime o titulo da pagina.

```
INSTALANDO DEV-BROWSER
=======================
  [1/3] Programa dev-browser ........ ok
  [2/3] Navegador de segundo plano .. ok
  [3/3] Skill dev-browser ........... ok

Pronto! A mineracao ja roda em segundo plano.
```

Edge (so pro [A]): vem com o Windows; se faltar, baixar em microsoft.com/edge.

Depois que tudo estiver [OK], seguir pro metodo escolhido.

---

### Metodo A, Reclame Aqui

#### Logica
Gateways de pagamento recebem reclamacoes de compradores. Quanto mais reclamacao sobre um produto especifico, mais gente comprou = oferta escalada. O script `minerador-reclameaqui.py` scrapa o Reclame Aqui usando Edge headless + dev-browser.

#### Tecnologia
- **Edge headless** sobe em background (porta 9333), passa Cloudflare sem ser bloqueado
- **dev-browser --connect** navega nas paginas do Reclame Aqui
- Script: `minerador-reclameaqui.py` na pasta da skill (`~/.claude/skills/minerador/`)
- Resultados salvos em `./mineracao/[data]-reclameaqui.json`

**Pre-requisitos:** Edge + dev-browser (ver Checagem de primeiro uso)

#### Gateways (7 foco low ticket)

| Gateway | Slug |
|---------|------|
| GGCheckout | `ggcheckout` |
| Yampi | `yampi` |
| Cakto | `cakto-pay` |
| Kirvano | `kirvano-pagamentos` |
| PerfectPay | `perfectpay` |
| Lastlink | `lastlink` |
| Eduzz | `eduzz` |

#### Passo 1, Perguntar configuracao

```
MINERACAO VIA RECLAME AQUI
===========================
Usa Edge headless pra scrapar reclamacoes recentes.

Quantas paginas por gateway? (2-20) [padrao: 10]
> [resposta ou Enter]

Max detalhes por gateway? (5-30) [padrao: 15]
> [resposta ou Enter]

Gateways (separar por virgula, ou Enter pra todos):
> [resposta ou Enter]

Tempo estimado: ~[X] minutos
Minerando...
```

#### Passo 2, Rodar o script

```bash
python ~/.claude/skills/minerador/minerador-reclameaqui.py [gateways] [paginas] [max_detalhes]
```

Rodar a partir do diretorio de trabalho do usuario (o JSON sai em `./mineracao/`).

Exemplos:
- `python minerador-reclameaqui.py`, todos os gateways suportados
- `python minerador-reclameaqui.py cakto,kirvano 10 15`, 2 especificos

O script:
1. Sobe Edge headless automaticamente
2. Navega no Reclame Aqui de cada gateway, paginando
3. Entra em cada reclamacao e extrai: data, conteudo, preco, cidade
4. Classifica: low_ticket / possivel / generico
5. Extrai nome do produto e nicho automaticamente
6. Salva JSON em `./mineracao/`
7. Mata Edge no final

Tempo: ~2-3 min por gateway (varia conforme a quantidade selecionada)

#### Passo 3, Ler resultados e mostrar

Ler o JSON gerado e agrupar por produto. Mostrar rankeado por frequencia:

```
PRODUTOS ENCONTRADOS, RECLAME AQUI
=====================================
[X] gateways | [X] reclamacoes | [X]s

#  | Recl. | Produto                        | Gateway    | Preco   | Nicho
---|-------|-------------------------------|-----------|---------|------------------
1  | [Xx]  | [nome]                         | [gateway]  | R$XX    | [nicho]
2  | [Xx]  | [nome]                         | [gateway]  | R$XX    | [nicho]
3  | [Xx]  | [nome]                         | [gateway]  | R$XX    | [nicho]
...

TERMOS PRA BUSCAR NA BIBLIOTECA DE ANUNCIOS:
  - "[nome produto 1]"
  - "[nome produto 2]"
  ...

============================================

[D] Ver detalhes de uma oferta (digite o numero)
[N] Nova mineracao com config diferente
[0] Voltar ao menu
```

#### Detalhe de oferta

```
DETALHE, [Nome do Produto]
===========================

Gateway: [gateway]
Reclamacoes: [X]
Nicho: [nicho]
Precos mencionados: [lista]

Reclamacoes:
  - [data] [cidade] "[titulo]"
    "[conteudo resumido]"
    URL: [link]
  ...

Proximo passo sugerido:
  → Buscar o nome do produto na Biblioteca de Anuncios do Meta
    (facebook.com/ads/library) e ver quantos anuncios ativos tem
  → Ou rodar o metodo [B] Biblioteca de Anuncios com esse nome

[0] Voltar pra lista
```


---

### Metodo B, Biblioteca de Anuncios (Meta)

#### Logica
A Biblioteca de Anuncios mostra TODOS os anuncios ativos no Brasil. Paginas com muitos anuncios ativos sobre o mesmo produto = oferta escalada. Buscar por palavras-chave de low ticket e ver quem ta rodando pesado.

#### Passo 1, Escolher nicho

```
BIBLIOTECA DE ANUNCIOS, META
===============================

Escolha o nicho pra buscar:

  [1] Geral (todos os nichos)
  [2] Saude / Emagrecimento
  [3] Artesanato / DIY
  [4] Culinaria
  [5] Beleza
  [6] Educacao / Concurso
  [7] Renda / Digital
  [8] Esoterico
  [9] Design / Social Media

Digite o numero:
```

#### Passo 2, Palavras-chave

Mostrar palavras-chave curadas do nicho escolhido, SEMPRE com a opcao [T] Todas as palavras no final. O usuario escolhe uma, varias (separadas por virgula), [T] ou digita a sua.

**[1] Geral:**
```
  1. pack                     6. combo
  2. mega pack                7. atividades
  3. kit completo             8. projetos
  4. +500                     9. R$19,90
  5. +1000                   10. R$9,90
```

**[2] Saude / Emagrecimento:**
```
  1. seca barriga             5. barriga chapada
  2. truque pra emagrecer     6. detox
  3. receitas fit             7. dieta
  4. desinchar                8. metabolismo
```

**[3] Artesanato / DIY:**
```
  1. croche                   5. costura moldes
  2. bordado                  6. trico
  3. amigurumi                7. patchwork
  4. feltro                   8. pintura em tecido
```

**[4] Culinaria:**
```
  1. bolo caseiro             5. brigadeiro gourmet
  2. confeitaria              6. marmita fit
  3. doces gourmet            7. bolo no pote
  4. salgados                 8. receitas lucrativas
```

**[5] Beleza:**
```
  1. unhas decoradas          5. design sobrancelha
  2. cilios                   6. penteados
  3. alongamento              7. nail art
  4. micropigmentacao         8. extensao capilar
```

**[6] Educacao / Concurso:**
```
  1. questoes comentadas      5. reforco escolar
  2. simulado                 6. plano de aula
  3. apostila                 7. provas resolvidas
  4. atividades infantis      8. educacao infantil
```

**[7] Renda / Digital:**
```
  1. renda extra              5. dropshipping
  2. PLR                      6. marketing digital
  3. canva templates          7. dinheiro online
  4. trafego pago             8. afiliado
```

**[8] Esoterico:**
```
  1. tarot                    5. simpatias
  2. signos                   6. meditacao
  3. mapa astral              7. cristais
  4. oracoes                  8. numerologia
```

**[9] Design / Social Media:**
```
  1. artes editaveis          5. templates canva
  2. logos prontos             6. identidade visual
  3. posts prontos            7. artes para redes
  4. feed instagram           8. stories prontos
```

Embaixo da lista do nicho, sempre mostrar:

```
  [T] Todas as palavras desse nicho

Escolha uma palavra-chave (numero), varias (ex: 1,3,5),
[T] pra todas, ou digite a sua:
> [resposta]
```

Se [T]: usar todas as palavras do nicho escolhido. Avisar o tempo: ~2 min por palavra (ex: 10 palavras = ~20 min). A Biblioteca costuma reduzir a leitura depois de ~8 buscas seguidas; se um termo voltar com bem menos anuncios que os outros, avisar no resultado em vez de tratar como oferta fraca.

#### Passo 2b, Pais dos anuncios

O padrao e o MUNDO TODO (`--pais ALL`), sem perguntar. So perguntar se o usuario pedir um pais especifico: Brasil = `--pais BR`, outro = `--pais US`, `--pais IT`, `--pais MX` etc. Fora do Brasil as paginas de venda vem em outro idioma e moeda: o ticket usa o numero lido sem converter. Cada termo le a lista INTEIRA da Biblioteca (teto de 3000 anuncios; ~18 anuncios a cada 4 segundos). So passar `--max N` (ex: `--max 800`) se o usuario pedir uma busca mais curta e rapida.

#### Passo 3, Minerar em segundo plano

Rodar o minerador (fica na pasta da skill), a partir do diretorio de trabalho do usuario:

```bash
python3 ~/.claude/skills/minerador/minerador-biblioteca.py "[termo1,termo2,...]" [nome-da-busca] [--pais BR]   # padrao: lista qualquer produto; acrescentar --so-info pra so infoproduto
```

Rodar com `run_in_background` (pode passar de 10 min) e mostrar:

```
MINERANDO NA BIBLIOTECA DE ANUNCIOS
=====================================
Termos: [lista]
Tempo estimado: ~[5 a 10 x qtd termos] min (mundo todo, le a lista inteira; termos com muitos resultados demoram mais)
Rodando em segundo plano (dev-browser), pode continuar usando o PC.
```

O script:
1. Abre cada termo na Biblioteca (Brasil, anuncios ativos) e rola ate o fim
2. Agrupa os anuncios por anunciante (quantidade, variacoes, dias rodando)
3. Tira so marca grande, loja fisica e app. QUALQUER produto entra (infoproduto ou fisico). O ranking e pelo MESMO criativo e texto repetido em muitos anuncios (campo `mv`, o "N anuncios usam este criativo e texto" da Biblioteca), NAO pela quantidade de criativos diferentes do mesmo produto. So entra anunciante com `mv` >= 10 (`--min-var N` muda). O link abre esse criativo
4. Abre a pagina de cada oferta e le preco e gateway
5. Classifica o ticket (low R$7-30, medio R$31-97, alto acima de R$97, sem preco) e o tipo (info, fisico, outro)
6. Salva `./mineracao/[data]-biblioteca-[nome].json` (ja rankeado pelo campo `score`)
7. Pula anunciantes que ja apareceram em levas anteriores (`./mineracao/vistos.txt`)

#### Passo 4, Mostrar em LEVAS DE 20

Ler o JSON e mostrar SEMPRE 20 ofertas por vez, na ordem do `score` (que e puxado por `mv`, o maior numero de anuncios usando o mesmo criativo e texto). NAO descartar nada por tipo ou ticket. Criativo repetido em muitos anuncios = validado e escalando; quantidade de criativos diferentes NAO e sinal de escala. Separar em tres tabelas: **Low ticket**, **Ticket medio** e **Outros** (ticket alto ou sem preco). Cada linha traz a coluna **Tipo** (info / fisico / outro). Se o usuario pedir so infoproduto, rodar com `--so-info`.

A tabela vai em MARKDOWN NORMAL (fora de bloco de codigo), pra o link ficar clicavel:

| # | | Anunciante | Mesmo criativo (mv) | Anuncios | Novos 14d | Fase | Dias (mediana) | Preco | Gateway | Tipo | Oferta | Link |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 🔥 | [adv] | [mv]x | [n] | [novos14] | [fase] | [idade_mediana]d | R$[preco final ou -] | [gw ou -] | [info/fisico/outro] | [o que vende, em poucas palavras] | [Abrir]([link]) |

- **Preco:** usar `pag.fim` (preco final da pagina); se vazio, os menores de `pag.precos`. Se tiver 2 planos, mostrar "R$10 / R$27".
- **Oferta:** resumir o que vende em ate 8 palavras, a partir de `hook` e `pag.titulo`. Nunca inventar o que nao esta la.
- **Link:** campo `link` (o criativo mais repetido do anunciante, o que tem `mv` anuncios).

**FOGUINHO, classificar cada oferta (opiniao: modelar essa daria bom?):**
- 🔥 **quente**, fase `subindo` (varios anuncios NOVOS dos ultimos 14 dias, e alguns ja passaram de 7 dias ativos = saíram do teste) + muitas variacoes + da pra replicar sem expert + producao barata (PDF, pack, planilha, kit). Oferta so antiga (fase `consolidada`) NAO e quente por padrao: provou lucro, mas pode estar estavel; marcar 🟡
- 🟡 **morno**, sinal bom mas falta algo (fase `teste`: poucos anuncios novos ainda sem provar que seguem ativos; ou `consolidada`; ou producao mais trabalhosa)
- Produto **fisico**: avaliar tambem margem, logistica e estoque antes de marcar 🔥
- ⚠ **risco**, direito autoral (marca, personagem, obra de terceiros), depende de expert/autoridade, prazo de edital/data, promessa de saude/dinheiro arriscada

Embaixo da tabela, uma linha de legenda: `🔥 quente | 🟡 morno | ⚠ risco`

Depois de mostrar a leva, anotar os anunciantes dela em `./mineracao/vistos.txt` (um por linha) e salvar a leva em `./mineracao/[data]-biblioteca-[nome]-leva[N].md`.

```
LEVA [N], [X] de [total] ofertas
====================================

[M] Mais 20 ofertas (proxima leva)
[N] Minerar outro termo
[T] Trocar de nicho
[0] Voltar ao menu
```

Quando acabar as ofertas: avisar e sugerir outro termo ou nicho.


---

## Regras gerais

1. Sempre manter o formato visual com `===` e tabelas pra parecer um software
2. Nunca inventar dados, so mostrar o que realmente encontrou no scraping
3. Se uma gateway nao retornar resultados, informar e seguir pra proxima
4. Se o scraping falhar em alguma gateway, informar e seguir pra proxima
5. Manter tom direto e objetivo, sem explicacoes longas durante a execucao
6. Sempre oferecer opcao de voltar ao menu
7. Salvar resultados de mineracao em `./mineracao/[data]-resultados.md` pra consulta futura
8. Esta skill so faz mineracao. Se o usuario pedir outra coisa (analisar oferta, funil, criativos, campanha), dizer que esta fora do escopo do /minerador e encerrar.
9. Listas de ofertas da Biblioteca: sempre em levas de 20, com 🔥/🟡/⚠ e link clicavel da Biblioteca

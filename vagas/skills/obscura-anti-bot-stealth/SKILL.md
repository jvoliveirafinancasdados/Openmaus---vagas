---
name: obscura-anti-bot-stealth
description: Use when a site returns an anti-bot interstitial (Cloudflare "Additional Verification Required", "Just a moment...", "Enable JavaScript and cookies to continue", "Security Check") instead of content, or when Obscura returns a challenge page instead of the real page. Covers choosing the stealth build, the serve+CDP retry loop, and verifying the collected content. Triggers: obscura, stealth, Cloudflare, anti-bot, challenge, captcha interstitial, br.indeed.com.
---

# Obscura contra bloqueio anti-bot

Diagnóstico e receita para extrair conteúdo quando o Obscura devolve a página de
desafio em vez do conteúdo real.

## Regra de ouro

`obscura fetch` é one-shot: ele despeja o DOM assim que a página carrega. Em
sites com desafio JS (Cloudflare), isso significa **despejar a página de
desafio**. Não é bug do Obscura — é limitação do `fetch`.

**Nunca conclua "o Obscura não funciona neste site" a partir de uma falha de
`fetch`.** O caminho certo para desafio é `serve` + CDP com retentativa.

## Passo 1 — confirme qual build está instalado

A feature `stealth` (TLS impersonation via wreq/BoringSSL + bloqueio de 3.520
rastreadores) só existe nos binários `*-stealth`. O build puro **aceita a flag
`--stealth` mas não faz TLS impersonation** — a flag existe, o efeito não.

```bash
obscura --version
obscura --help          # a descrição da flag --stealth cita "with the stealth build feature"
ls -l <binario>        # compare com o tamanho do asset oficial da release
```

Build oficial (GitHub h4ckf0r0day/obscura, Apache-2.0), nomes de asset:
`obscura-x86_64-linux-stealth.tar.gz` (com render) e
`obscura-x86_64-linux-no-render-stealth.tar.gz` (sem render, menor).

Verifique o download contra `SHA256SUMS` da própria release antes de usar:

```bash
curl -sSL -o SHA256SUMS https://github.com/h4ckf0r0day/obscura/releases/download/<tag>/SHA256SUMS
grep "<nome-do-asset>" SHA256SUMS | sed 's/<asset>/arquivo-local/' | sha256sum -c -
```

## Passo 2 — suba o servidor com stealth

```bash
obscura serve --stealth --port <porta-livre> --storage-dir <dir>
```

Portas 9222 e 9333 costumam estar ocupadas (outro Obscura/MCP). Teste antes:
`python3 -c "import socket;s=socket.socket();s.bind(('127.0.0.1',9444));print('ok')"`.

Use `--storage-dir` para persistir cookies entre rodadas: o Cloudflare emite
`__cf_bm` e `__cflb` que valem para reutilizar a sessão.

## Passo 3 — loop de retentativa via CDP

O padrão que funciona: navegar, esperar o desafio resolver, e **recarregar
quando a página não for mais o desafio**. O Cloudflare resolve o JS sozinho
("Verification successful. Waiting for … to respond") mas o redirect final
precisa de um novo carregamento.

```
loop até N segundos:
  extrair { titulo, contagem_de_cards }
  se contagem_de_cards > 0: PRONTO
  se titulo casa /Security Check|Additional Verification|Just a moment/:
      a cada 2 rodadas: Page.navigate de novo na mesma URL
  senão: Page.reload
```

Não等待 por título fixo: o título do conteúdo varia. Espere pelo **contador de
cards do DOM** (`div.job_seen_beacon`, `li[data-jk]`, `a.jcs-JobTitle`).

Referência de implementação em Node puro (sem dependências): WebSocket nativo
do Node 22+, `http.get` em `/json/version` para o
`webSocketDebuggerUrl`, depois `Target.createTarget` →
`Target.attachToTarget` (flatten) → `Page.enable` / `Runtime.enable` /
`Network.enable` → `Page.navigate` → `Runtime.evaluate` com `returnByValue`.

## Passo 4 — verifique o conteúdo, não o exit code

`fetch` e `serve` retornam **exit 0 mesmo bloqueados**. Os sinais de sucesso
são: `document.title` = título real do conteúdo, contagem de cards > 0, e
cookies `__cf_bm`/`__cflb` presentes. Verifique com `Network.getAllCookies`.

Também confira o texto do desafio: "Verification successful" no meio da página
significa que o JS rodou mas o redirect não.

## Passo 5 — robots.txt e limites

Confira o robots.txt da origem antes de coletar em escala. No br.indeed.com o
grupo `Claude-User` tem `Allow: /` e `&start=0..90`; o grupo `*` tem
`Disallow: /jobs/BR/` (via prefixo regional). Use `&start=` dentro do
intervalo permitido e respeite o volume. Nunca desabilite `--obey-robots`
em coleta de terceiros sem consentimento.

## O que NÃO fazer

- Não concluir "site bloqueia o Obscura" só porque `fetch` voltou challenge.
- Não usar o build puro esperando TLS impersonation (a flag mente).
- Não usar `sleep` fixo como espera: espere por condição do DOM.
- Não tratar exit 0 como sucesso.
- Não rodar `obscura fetch` em loop apertado: use `obscura scrape` ou um
  driver CDP com fila.

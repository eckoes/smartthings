# Extrair só a tabela de Santarém → Benavente (quase em tempo real) para embebed em `iframe`

A forma mais robusta é **não** fazer `iframe` direto do `traumas.online`, mas sim:

1. Criar um endpoint teu (proxy) que vai buscar a página original.
2. Extrair apenas a tabela/linhas com `Distrito = Santarém` e `Concelho = Benavente`.
3. Servir uma página HTML mínima com essa tabela.
4. Embebed essa página tua num `iframe`.

> Nota: `iframe` direto pode falhar por `X-Frame-Options`/`CSP`; além disso, CORS impede scraping direto no browser.

## Exemplo rápido (Node.js + Express + Cheerio)

```bash
npm i express axios cheerio
```

```js
// server.js
import express from 'express';
import axios from 'axios';
import * as cheerio from 'cheerio';

const app = express();
const PORT = 3000;

// URL de origem (a mesma que indicaste)
const SOURCE_URL = 'https://traumas.online/occurrences/distrito/Lisboa?sid=9';

// Cache simples para não sobrecarregar a origem
let cache = { html: null, ts: 0 };
const CACHE_MS = 15000; // 15s

async function getSourceHtml() {
  const now = Date.now();
  if (cache.html && now - cache.ts < CACHE_MS) return cache.html;

  const resp = await axios.get(SOURCE_URL, {
    headers: {
      // opcional: user-agent mais realista
      'User-Agent': 'Mozilla/5.0 (compatible; smartthings-proxy/1.0)',
    },
    timeout: 15000,
  });

  cache = { html: resp.data, ts: now };
  return cache.html;
}

function extractBenaventeTable(html) {
  const $ = cheerio.load(html);

  // Ajusta este seletor à estrutura real da página
  const table = $('table').first();
  if (!table.length) return '<p>Sem tabela encontrada.</p>';

  const outRows = [];

  table.find('tr').each((_, tr) => {
    const cols = $(tr)
      .find('th,td')
      .map((__, c) => $(c).text().trim())
      .get();

    // Mantém cabeçalho
    if ($(tr).find('th').length) {
      outRows.push($(tr).toString());
      return;
    }

    // Filtro flexível: procurar "Santarém" e "Benavente" na linha
    const rowText = cols.join(' | ').toLowerCase();
    if (rowText.includes('santarém') && rowText.includes('benavente')) {
      outRows.push($(tr).toString());
    }
  });

  if (outRows.length <= 1) {
    return '<p>Sem ocorrências para Santarém / Benavente neste momento.</p>';
  }

  return `
    <table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse;width:100%;font-family:Arial,sans-serif;font-size:14px;">
      ${outRows.join('\n')}
    </table>
    <p style="font:12px Arial;color:#666">Atualizado: ${new Date().toLocaleString('pt-PT')}</p>
  `;
}

app.get('/embed/benavente', async (_req, res) => {
  try {
    const html = await getSourceHtml();
    const tableHtml = extractBenaventeTable(html);

    res.setHeader('Content-Type', 'text/html; charset=utf-8');
    res.send(`
      <!doctype html>
      <html lang="pt">
      <head>
        <meta charset="utf-8" />
        <meta http-equiv="refresh" content="30" />
        <meta name="viewport" content="width=device-width, initial-scale=1" />
        <title>Santarém / Benavente</title>
      </head>
      <body style="margin:0;padding:8px;background:#fff;">
        ${tableHtml}
      </body>
      </html>
    `);
  } catch (e) {
    res.status(502).send(`<p>Erro ao obter dados em tempo real: ${String(e.message || e)}</p>`);
  }
});

app.listen(PORT, () => {
  console.log(`Server em http://localhost:${PORT}`);
});
```

Executar:

```bash
node server.js
```

## Embebed com `iframe`

```html
<iframe
  src="https://TEU-DOMINIO/embed/benavente"
  width="100%"
  height="500"
  style="border:0"
  loading="lazy"
></iframe>
```

## Dicas importantes

- Se a página original for renderizada por JavaScript, usa Playwright/Puppeteer em vez de Cheerio.
- Se o site tiver anti-bot, podes precisar de cache mais agressiva e intervalos maiores.
- Confirma sempre os termos de uso do site antes de scraping em produção.

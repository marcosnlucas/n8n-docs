---
title: Coletar links de "Manual de Uso" com Apps Script
description: Atualize automaticamente uma coluna com o PDF de manual localizado na PDP de um site modelo.
---

## Estrutura da planilha

Organize a planilha com estes campos:

| Coluna | Conteúdo                                    |
| ------ | ------------------------------------------- |
| A      | URL do produto no ecommerce de origem       |
| B      | Título/H1 do produto (via `IMPORTXML`)      |
| C      | Link do manual de uso encontrado (resultado) |

> Dica: na coluna **B**, use `=IF(A2="",,IMPORTXML($A2,"//h1"))` ou um seletor equivalente.

## Código Apps Script

1. Na planilha, acesse **Extensões → Apps Script** e substitua o conteúdo pelo script abaixo.
2. Ajuste os valores dentro de `CONFIG` para corresponder à estrutura do site modelo (veja comentários no código).

```javascript
const CONFIG = {
  sheetName: 'Página1',          // Nome da aba que contém os dados
  firstDataRow: 2,               // Linha onde começam os produtos (ignore cabeçalhos)
  urlColumn: 1,                  // Coluna A
  titleColumn: 2,                // Coluna B (H1 importado via IMPORTXML)
  manualColumn: 3,               // Coluna C (resultado)
  delayBetweenRequestsMs: 1000,  // Ajuste se o site bloquear requisições seguidas
  modelSite: {
    searchUrl: 'https://site-modelo.com/busca?q={{query}}',
    // Expressão que captura cada resultado de produto na página de busca.
    // match[1] deve ser o href do produto; match[2] o texto do link.
    productLinkPattern: /<a[^>]+href="([^"]+)"[^>]*class="product-card"[^>]*>([\s\S]*?)<\/a>/gi,
    // Expressão que encontra o link para o PDF dentro da PDP.
    manualLinkPattern: /<a[^>]+href="([^"]+pdf)"[^>]*>(?:[^<]*Manual de Uso[^<]*)<\/a>/i,
    baseUrl: 'https://site-modelo.com' // Usado para completar links relativos
  }
};

function onOpen() {
  SpreadsheetApp.getUi()
    .createMenu('Produtos')
    .addItem('Atualizar links do manual', 'updateManualLinks')
    .addToUi();
}

function updateManualLinks() {
  const sheet = SpreadsheetApp.getActive().getSheetByName(CONFIG.sheetName);
  if (!sheet) {
    throw new Error(`Aba "${CONFIG.sheetName}" não encontrada.`);
  }

  const lastRow = sheet.getLastRow();
  if (lastRow < CONFIG.firstDataRow) {
    return;
  }

  for (let row = CONFIG.firstDataRow; row <= lastRow; row++) {
    const productUrl = sheet.getRange(row, CONFIG.urlColumn).getValue();
    const productTitle = sheet.getRange(row, CONFIG.titleColumn).getValue();
    if (!productUrl || !productTitle) {
      continue;
    }

    try {
      const manualLink = findManualForTitle(productTitle);
      sheet.getRange(row, CONFIG.manualColumn).setValue(manualLink || 'Não encontrado');
    } catch (error) {
      console.error(`Linha ${row}: ${error.message}`);
      sheet.getRange(row, CONFIG.manualColumn).setValue('Não encontrado');
    }

    Utilities.sleep(CONFIG.delayBetweenRequestsMs);
  }
}

function findManualForTitle(title) {
  const searchHtml = fetchHtml(CONFIG.modelSite.searchUrl.replace('{{query}}', encodeURIComponent(title)));
  const productHref = findMatchingProductLink(searchHtml, title);
  if (!productHref) {
    return '';
  }

  const productHtml = fetchHtml(makeAbsoluteUrl(productHref));
  return findManualLink(productHtml);
}

function findMatchingProductLink(html, expectedTitle) {
  const regex = new RegExp(CONFIG.modelSite.productLinkPattern);
  const normalizedExpected = normalizeText(expectedTitle);
  let match;

  while ((match = regex.exec(html)) !== null) {
    const candidateHref = match[1];
    const candidateText = stripHtml(match[2]);
    if (!candidateHref || !candidateText) {
      continue;
    }

    if (titlesMatch(normalizeText(candidateText), normalizedExpected)) {
      return candidateHref;
    }
  }

  return '';
}

function findManualLink(html) {
  const anchorRegex = new RegExp(CONFIG.modelSite.manualLinkPattern);
  const match = anchorRegex.exec(html);
  return match ? makeAbsoluteUrl(match[1]) : '';
}

function titlesMatch(candidate, expected) {
  return candidate === expected || candidate.includes(expected) || expected.includes(candidate);
}

function normalizeText(text) {
  return removeDiacritics(String(text).toLowerCase().trim()).replace(/[^a-z0-9]+/g, ' ');
}

function stripHtml(fragment) {
  return String(fragment).replace(/<[^>]*>/g, ' ').replace(/\s+/g, ' ').trim();
}

function fetchHtml(url) {
  const response = UrlFetchApp.fetch(url, { muteHttpExceptions: true, followRedirects: true });
  if (response.getResponseCode() >= 400) {
    throw new Error(`Falha ao carregar ${url}: HTTP ${response.getResponseCode()}`);
  }
  return response.getContentText();
}

function removeDiacritics(text) {
  return text.normalize('NFD').replace(/\p{M}/gu, '');
}

function makeAbsoluteUrl(href) {
  if (!href) {
    return '';
  }
  if (/^https?:/i.test(href)) {
    return href;
  }
  const base = CONFIG.modelSite.baseUrl.replace(/\/$/, '');
  const path = String(href).startsWith('/') ? href : `/${href}`;
  return `${base}${path}`;
}
```

## Como adaptar ao seu site modelo

- **`searchUrl`**: troque por uma URL de busca que retorne resultados usando o título do produto como parâmetro.
- **`productLinkPattern`**: substitua pela expressão que capture cada cartão/linha de produto na página de resultados. Uma forma fácil é copiar o HTML do cartão e transformar as classes em partes da expressão.
- **`manualLinkPattern`**: ajuste para representar o HTML do link “Manual de Uso” dentro da PDP. Inclua trechos do texto ou classes exclusivas.
- **`baseUrl`**: informe o domínio do site modelo para completar caminhos relativos.

Teste a expressão no console do Apps Script (`Executar → Executar função findManualForTitle`) antes de liberar para a planilha inteira.

## Automação

- Execute manualmente o menu **Produtos → Atualizar links do manual**.
- Ou crie um gatilho (**Editor de Apps Script → Configurações do projeto → Gatilhos**) para rodar `updateManualLinks` a cada hora ou após uma edição na planilha.
- O script escreverá `Não encontrado` quando não localizar um PDF com a âncora “Manual de Uso”.

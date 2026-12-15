# How to read the research sheets

Follow [setup](setup.md) and start with the supplied input. Keep the first column intact so later observations update the intended row.

| Workflow | Compare | Watch out for |
| --- | --- | --- |
| [Crossref](../workflows/doi-library.json) | Search two topics weekly and join on lowercase DOI. | When a paper matches both topics the first topic wins. Verify the date and any updates at the publisher. |
| [Flipp](../workflows/basket-comparison.json) | Check milk and eggs by postal code. Filter for one currency and comparable sizes. | A missing total indicates an incomplete basket. A limited search can miss a better offer. Format postal codes as plain text. |
| [Economic calendar](../workflows/calendar-windows.json) | Inspect USD and EUR high-impact windows. Adjust the time zone and the minutes before and after events. | Filter on the latest check before planning. Revised windows may leave historical rows behind. Confirm actual event times with the source. |
| [Brazil CNPJ](../workflows/cnpj-watch.json) | Refresh the Campinas sample by company registration number every 28 days. | Five active businesses are a sample. Missing from the next sample does not mean a business closed. Check the reference month. |

## Exemplo em português

Crie uma aba **Empresas** com os cabeçalhos do [CSV](../examples/cnpj-watch.csv). Em **Set search inputs**, ajuste a cidade, a UF e os códigos CNAE. Mantenha os códigos como texto. Compare a coluna `referencia` antes de interpretar uma alteração. O fluxo grava o identificador com o prefixo `BR-` para preservar os zeros iniciais.

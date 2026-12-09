# Markdowneditor

En fristående Markdowneditor med svensk meny, förhandsgranskning och stöd för Mermaid. Du kan öppna, skapa och spara lokala Markdownfiler.

## Använd editorn

[Ladda ned ZIP-filen](https://github.com/davidsenseit/markdowneditor/archive/refs/heads/main.zip), packa upp den och öppna `markdowneditor.html` i webbläsaren. Editorn fungerar offline och kan kopieras mellan projekt som en enda fil.

I förhandsgranskningen kan du välja typsnitt och textstorlek. För att skapa en PDF klickar du på **Exportera till PDF** och väljer **Spara som PDF** i webbläsarens utskriftsdialog. PDF-filen använder A4 och samma typografi som förhandsgranskningen.

Under **Hjälp** finns en guide och kopierbara exempel för Markdown och Mermaid.

## Verifiering av PDF-export

- **8 december 2026 (UTC), efter [PR #5](https://github.com/davidsenseit/markdowneditor/pull/5):** Offlineeditorn testades i Chromium på Linux. Exportknappen anropade utskrift när typsnitten var klara. I webbläsarens PDF-utskrift behölls textstorleken, EB Garamond bäddades in och svensk text med å, ä och ö gick att söka. I testmiljön var Garamond kopplat till EB Garamond.
- **Återstår:** Prov i Edge på Windows med Garamond installerat och **Spara som PDF** i utskriftsdialogen.

## Licens

Editorns egen kod omfattas av [MIT-licensen](LICENSE). Tredjepartslicenser och källkodshänvisningar finns i HTML-filen under **Hjälp → Om och licenser**.

Utvecklad av [Sense-IT.se](https://sense-it.se).

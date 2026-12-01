# sportkit - note di progetto (leggere PRIMA di lavorare)

## Cos'e'
Negozio di prodotti e accessori sportivi: borracce, borse, fasce, tappetini, attrezzatura per ogni sport. E' un catalogo multi-sport con e-commerce acceso, non un marchio di abbigliamento.

## Decisioni di Mirco (1/12/2026)
- Creata con `..\nuovo_sito.ps1 -Nome sportkit -Brand "Sportkit" -Lingue it,en -Shop -Accento #0b6cf0` (clone di mistraltemplate1).
- Prodotti fisici, categorie per sport/tipo di accessorio, meno click possibili nell'acquisto (filosofia come ecommercealfolio1).
- Repo gemella: **sportwear** (linea di abbigliamento sportivo). Qui solo accessori e attrezzatura, niente abbigliamento. Link incrociati tra i due siti utili.
- Altri progetti sport gia' esistenti: `esport` e `techsportwear` (vedi i loro README prima di sovrapporre contenuti).

## Da definire (non inventare, chiedere a Mirco)
- Elenco prodotti, categorie, prezzi, fornitori: non ancora comunicati.
- Contatti: email, WhatsApp e endpoint form sono vuoti in `_config.yml`.
- Testi segnaposto in home, servizi, chi siamo (IT e EN): riscrivere, poi `python automation\allinea_hash.py` se si traduce a mano.

## Regole di lavoro
- Fix minimali e veloci, script singoli, niente riscritture (preferenza di Mirco).
- Regole del template, checklist e automazioni: `CLAUDE.md` e `docs/CLONAZIONE.md`.
- Dopo ogni sessione annotare qui cosa e' stato fatto e cosa resta.

## Registro
- 01/12/2026: repo creata e pubblicata su Pages: https://cialdecompatibili-netizen.github.io/sportkit/ (admin: /admin/).

# Deploy della GitHub Wiki

Questa cartella è pronta per il repository Git separato della Wiki:

```powershell
git clone https://github.com/DegrassiAaron/refactor-tactics-main.wiki.git
cd refactor-tactics-main.wiki
```

Copia **il contenuto** di questa cartella nella root del clone, quindi:

```powershell
git add .
git commit -m "docs: populate RefactorTactics GitHub Wiki"
git push
```

La pagina iniziale è `Home.md`. La navigazione laterale è `_Sidebar.md`.

## Aggiornamenti futuri

La versione sorgente della documentazione può continuare a vivere in `refactor-tactics-main/docs/wiki` e `docs/characters`.
Questa cartella è la variante **GitHub-Wiki-ready**, con pagine flat e link convertiti.

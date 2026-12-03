# PT Dream

Painel da PT no Tibia (mundo Collabra): level, XP diária, metas, ranking do servidor, boost/TC e vendas.

- **Site:** GitHub Pages (pasta raiz da branch `main`).
- **Atualização:** `.github/workflows/update.yml` começa todo dia às 4:50 (Brasília), espera o server save (10h de Berlim) e lê o highscore assim que ele vira; rodadas de reserva às 6:40, 8:40 e 11:40 completam o que faltar, lê o highscore na API TibiaData e grava em `data/`. Só aceita páginas com dados de depois do server save; a primeira leitura válida do dia fica e as seguintes só completam o que falta. O ranking do GuildStats só é gravado quando a XP dele bate com a diferença do highscore oficial.
- **Split:** aba Split. Cola o Party Hunt Analyser, soma as hunts do dia (o dia vira às 4:50), desconta prey e boost e mostra quem transfere para quem. Fica salvo no Firestore (`splits/AAAA-MM-DD`).
- **Edição (vendas, chars, metas, servidores):** Firebase Firestore. Só e-mails liberados em `firestore.rules` (ou no campo `editores` de `config/main`) podem editar.

Para rodar a atualização na hora: aba **Actions** → **Atualizar dados** → **Run workflow**.

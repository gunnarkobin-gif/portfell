# Portfell

Mobiilne veebiäpp aktsiaportfelli päevaliikumiste vaatamiseks.

- Positsioonid: `positions.csv`, mille Claude'i ajastatud ülesanne "Positsioonid Drive'ist äppi (GitHub)" toob iga tund Google Drive'ist (PORTFELL_positions.csv, leitakse nime, mitte faili ID järgi).
- Hinnad: FMP (financialmodelingprep.com), päritakse otse telefonist iga minut.
- FMP API võti salvestatakse ainult seadme brauserisse (localStorage), mitte reposse.

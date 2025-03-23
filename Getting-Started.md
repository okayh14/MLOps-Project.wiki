ideen

- branching strategie

funktionstüchtiger stand ist main
davon abgebrancht für production auf azure ist production
auf branch testing werden tests implementiert
auf branch develop wird entwickelt

also wenn du entwickelst kannst du von develop einen branch feature/xy abbranchen
oder für bug fixes bugfix/xy

das dann rein mergen in develop
dann testing abbranchen von dem develop
da tests machen
dann das in main mergen

(oder so...)

- vs code setup: flake8 und black in extensions aktivieren
- how to test_ test befehle in terminal
- neuen api endpoint hinzufügen -> wie und wo
- neue files hinzufügen: wie und wo
- uvicorn requestst testen
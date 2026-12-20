# Come verificare lo stato di Python e pip su un nuovo PC (Windows, PowerShell 7)

Quando si configura un nuovo ambiente di lavoro su Windows, la tentazione è di lanciare subito `pip install` e iniziare a scrivere codice. È il modo più rapido per ritrovarsi, settimane dopo, con librerie fantasma, conflitti di versione e script che funzionano solo su una macchina.

Prima di installare qualsiasi pacchetto, conviene dedicare cinque minuti a una breve ricognizione. L'obiettivo è rispondere a quattro domande fondamentali: quale interprete Python stiamo usando davvero, se `pip` punta a quell'interprete, cosa è già presente nel sistema e in quale cartella finiranno le nostre future librerie.

## 1. Scoprire quale Python risponde per primo

Su Windows è molto facile ritrovarsi con più versioni di Python installate, o con "scorciatoie" di sistema che si spacciano per Python. Il primo passo è chiedere a PowerShell quali eseguibili trova seguendo l'ordine del `PATH`:

```powershell
where.exe python
```

Il risultato è un elenco in ordine di priorità: la prima riga indica esattamente l'eseguibile che verrà avviato ogni volta che digiterai `python`. Se tra le voci compare un percorso come `...\AppData\Local\Microsoft\WindowsApps\python.exe`, non spaventarti: è semplicemente l'alias predefinito di Windows che apre il Microsoft Store quando Python non è installato. Finché non occupa la prima posizione, puoi ignorarlo.

## 2. Controllare la versione attiva

Una volta individuato l'eseguibile principale, verifichiamo a quale versione corrisponde:

```powershell
python --version
```

È un controllo rapido, ma fondamentale per assicurarsi di stare lavorando con la release che ci aspettiamo e non con una vecchia versione rimasta nel sistema.

## 3. Assicurarsi che pip appartenga allo stesso Python

Uno degli errori più comuni quando si inizia è lanciare `pip install` dando per scontato che installi i pacchetti per lo stesso Python che usiamo per eseguire gli script. Se ci sono più installazioni sul PC, i due comandi possono disallinearsi facilmente.

Per evitare sorprese, la buona abitudine è non usare mai `pip` da solo, ma invocarlo sempre come modulo dell'interprete attivo:

```powershell
python -m pip --version
```

Osserva il percorso riportato alla fine dell'output (ad esempio `...\Python314\Lib\site-packages\pip`): deve risiedere dentro la cartella dello stesso Python individuato al punto 1. Usare `python -m pip` ti garantisce che le librerie vengano legate esattamente a quell'interprete.

## 4. Vedere cosa è già installato

Prima di aggiungere nuovi mattoni, guardiamo com'è fatta la stanza vuota:

```powershell
python -m pip list
```

Su un'installazione nuova e pulita dovresti vedere pochissime voci: tipicamente solo `pip` e, a volte, `setuptools`. Se invece trovi già una lunga lista di librerie, significa che quell'ambiente è già stato usato o configurato da qualche altro installer.

## 5. Verificare che non ci siano dipendenze rotte

Se nel passaggio precedente hai trovato dei pacchetti preinstallati (o vuoi semplicemente essere sicuro della salute dell'ambiente), puoi chiedere a `pip` di controllare la coerenza interna delle librerie:

```powershell
python -m pip check
```

Il risultato ideale è `No broken requirements found.`, a conferma che nessuna libreria presente richiede versioni mancanti o incompatibili di altri pacchetti.

## 6. Controllare la configurazione nascosta di pip

A volte `pip` si comporta in modo strano (cercando pacchetti su server interni aziendali o applicando opzioni insolite) perché esiste un file di configurazione attivo nel sistema o nel profilo utente. Per verificarlo:

```powershell
python -m pip config list
```

Se il comando non restituisce nulla, ottimo: significa che `pip` sta usando i comportamenti standard e i repository ufficiali (PyPI). Se invece compaiono delle voci, vale la pena capirne l'origine prima di procedere con qualsiasi installazione.

## 7. Capire dove finiranno i pacchetti

Quando installerai una libreria, finirà in una cartella specifica sul disco. Python gestisce principalmente due posizioni: quella di sistema (globale) e quella legata al singolo utente. Per vedere esattamente quali sono sul tuo PC, esegui questa breve riga:

```powershell
python -c "import site; print(site.getsitepackages()); print(site.ENABLE_USER_SITE, site.getusersitepackages())"
```

La prima riga dell'output mostra le cartelle di sistema, usate di default. La seconda mostra se la cartella "user site" è abilitata e qual è il suo percorso (viene usata quando si lancia `pip install --user`). Per accertarti che non ci siano già pacchetti nascosti nel tuo profilo utente, puoi verificare se quella cartella esiste davvero:

```powershell
Test-Path "C:\Users\<utente>\AppData\Roaming\Python\Python314\site-packages"
```

Se PowerShell risponde `False`, il profilo utente è completamente pulito.

## 8. Creare una fotografia iniziale (snapshot)

Ora che sai esattamente com'è configurato l'ambiente, conviene salvare un punto di partenza. In questo modo, se tra qualche mese vorrai capire cosa hai aggiunto o aggiornato nel tempo, avrai un riferimento preciso da confrontare:

```powershell
New-Item -ItemType Directory -Force -Path "C:\GitRepositories" | Out-Null
$ts = Get-Date -Format "yyyyMMdd_HHmmss"
python -m pip list | Out-File -FilePath "C:\GitRepositories\pip_list_$ts.txt" -Encoding utf8
```

Questo blocco crea la cartella `C:\GitRepositories` (se non esiste già), genera un timestamp con data e ora attuali e salva l'elenco dei pacchetti in un file di testo nominato in modo univoco.

---

## Riferimento rapido

Una volta compresa la logica dietro ogni passaggio, puoi usare questa tabella come promemoria veloce:

| Cosa verificare | Comando |
|---|---|
| Interprete in uso | `where.exe python` |
| Versione attiva | `python --version` |
| Collegamento tra pip e Python | `python -m pip --version` |
| Pacchetti già installati | `python -m pip list` |
| Integrità delle dipendenze | `python -m pip check` |
| Configurazioni attive di pip | `python -m pip config list` |
| Cartelle di installazione | `python -c "import site; ..."` |
| Salvataggio dello snapshot | `python -m pip list \| Out-File ...` |
# Critical Tracker

Centrale operativa per i gruppi di Protezione Civile: mappa, emergenze, squadre, mezzi, allerte ufficiali e bot Telegram, in un solo programma per Windows.

## Scaricare il programma

1. Apri la pagina dell'[ultima versione](../../releases/latest).
2. Scarica il file `Critical-Tracker-Setup-X.Y.Z.exe`.
3. Avvialo e segui i passaggi.

Per aggiornare, chiudi Critical Tracker e installa la nuova versione sopra quella attuale: i dati restano al loro posto. Dalla versione 0.1.12 il programma avvisa da solo quando esce un aggiornamento.

Serve Windows 10 o 11 a 64 bit.

## Controllare il file scaricato

Accanto a ogni installatore c'è un file `.sha256`. In PowerShell il comando qui sotto deve dare lo stesso codice:

```powershell
Get-FileHash .\Critical-Tracker-Setup-X.Y.Z.exe
```

## Avvertenza

Critical Tracker è uno strumento di supporto. Le allerte vanno sempre verificate sui canali ufficiali e non sostituisce il 112.

Questo repository contiene solo gli installatori. Condizioni d'uso nel file [LICENZA.md](LICENZA.md).

# Report ricerca — Article Generator, 2026-12-01

## Query

- "Pi v1.7.0 release notes program resume OSC 7577"
- "Pi documentation terminal setup program resume"
- "Program Resume Protocol OSC 7577 specification Rex docs"

## Cinque risultati principali

1. [Pi v1.7.0, release notes ufficiali](https://github.com/earendil-works/pi/releases/tag/v1.7.0): ripresa sessione via OSC 7577, --agent-dir, flag di restrizione ripetuti, telemetria di installazione rimossa.
2. [Pi docs, Terminal setup — Program resume](https://docs.pi.dev/latest/terminal-setup#program-resume): contenuto del comando, quando Pi lo aggiorna o lo rimuove, regole di fiducia per Rex.
3. [Specifica Program Resume Protocol (OSC 7577), Rex Docs](https://www.superlogical.com/rex/docs/build/program-resume): formato del report, token, modello di minaccia, discrezionalità del terminale.
4. [Pi v1.7.0, sezione Added](https://github.com/earendil-works/pi/releases/tag/v1.7.0): generazione immagini in codemode con Radius e opzioni aspectRatio/size.
5. [Pi v1.7.0, sezione Changed](https://github.com/earendil-works/pi/releases/tag/v1.7.0): prompt cache GitHub Copilot preservata cambiando thinking level su modelli supportati.

## Tema scelto e motivazione

**Pi 1.7: ripresa delle sessioni dopo il riavvio del terminale con OSC 7577.** Novità operativa verificabile su fonti primarie, circoscritta e con requisiti e limiti chiari (token, regole di fiducia, flag ripetuti); riguarda funzionalità di uno strumento per sviluppatori, non marketing né infrastruttura generica. Nessun articolo del repository (66 file al commit e2f9d118) copre Pi o OSC 7577.

## Limiti verificati

La ripresa è un suggerimento: il terminale può ignorarla o rifiutarla. Pi riporta solo se OSC7577_TOKEN è impostato; tmux e screen non inoltrano i report. Per Rex servono regole di fiducia per ogni combinazione di flag. Non verificato: quali terminali oltre a Rex supportino il protocollo; nessun test pratico eseguito, nessun benchmark.

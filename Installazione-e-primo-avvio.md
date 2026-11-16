# Installazione e primo avvio

## Cosa serve

- Windows a 64 bit e una telecamera riconosciuta dal sistema.
- Telecamera con qualità **Full HD 1080p (1920 × 1080)** e almeno **30 FPS effettivamente elaborati** dall'app durante la prova.
- Un supporto rigido per fissare la telecamera indicativamente a **30 cm dalla pista**, con il traguardo e la zona utile ben visibili.
- Da 2 a 8 partecipanti con una macchina per ciascuno.

LapLens è pensato per macchinine in scala **1:76 e 1:64**. Altre scale possono essere provate, ma non sono l'obiettivo della configurazione di riferimento e il loro funzionamento non è garantito.

Il runtime .NET necessario è incluso nell'installer. CPU, RAM e GPU minime non sono ancora state stabilite con prove sufficienti. La risoluzione e gli FPS dichiarati dalla telecamera non garantiscono la stessa frequenza elaborata dal computer: verifica immagine e FPS in **Vedi rilevazioni**, anche durante i passaggi delle auto. Se la camera arriva a 30 FPS ma l'app ne elabora meno, il requisito non è soddisfatto.

I 30 cm sono l'altezza di riferimento per preparare la ripresa e disegnare la ROI, non una garanzia universale: inquadratura, ottica, luce, dimensioni della pista e velocità delle auto possono richiedere aggiustamenti e prove.

## Installa

1. Apri la [release 0.0.206 beta](https://github.com/rovi92/Race-Turbo-Racing-Releases/releases/tag/v0.0.206) e scarica l'installer Windows x64.
2. Chiudi eventuali copie aperte dell'app e avvia l'installer.
3. Scegli la cartella e, se lo desideri, crea l'icona sul desktop.
4. Avvia LapLens e collega la telecamera.

La 0.0.205 è precedente al cambio di nome e nell'installer e nell'app mostra ancora il nome originale.

L'installer non è firmato Authenticode: Windows potrebbe indicare un editore sconosciuto. Scarica l'installer dalla pagina ufficiale indicata sopra.

Nella Home puoi scegliere **Nuova gara**, consultare la cronologia, aprire le impostazioni o leggere le patch note. La lingua può essere scelta dalle bandierine.

Continua con [telecamera e pista](Telecamera-pista-e-traguardo).

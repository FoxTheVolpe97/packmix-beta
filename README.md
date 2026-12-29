# Spesa Serena — beta Android

Versione 0.5.4 — La mia spesa (29 dicembre 2026).

[Scarica l'APK beta 0.5.4](https://github.com/FoxTheVolpe97/packmix-beta/raw/refs/heads/main/PackMix-0.5.4-SpesaSerena-beta.apk)

- Lista permanente, spunte grandi per reparto, stima salvata e prezzi personali modificabili in negozio; totale e carrello ricalcolati. Dati sul dispositivo.
- Messaggio WhatsApp compatto, senza duplicare marca e quantità; PDF A4 con lista e prezzi.
- Ricerca dei cataloghi online bilanciata per rivenditore con richieste limitate, deduplicazione e confronto dei totali per negozio; i totali incompleti sono espliciti.
- Ricontrollo puntuale dalla fonte Prezzialimentari.it e collegamento alla pagina del rivenditore. Prezzi online, scorte e prezzi in filiale non garantiti. Non è uno scraping diretto dei siti dei supermercati.
- Un solo negozio: alternative vincolate al rivenditore o alla filiale.
- Serena IA online facoltativa, attiva con Cloudflare Workers AI; nessuna chiave nell'app. [Configurazione backend](server/serena/README.md).
- Android 8+, stesso package e firma beta; aggiornamento compatibile con dati locali esistenti. Versione di test.

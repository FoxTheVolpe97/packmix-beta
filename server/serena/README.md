# Serena online
Un solo Worker Cloudflare, con Workers AI binding e Qwen3.8-27B. Nessuna chiave nell'app. Il modello interpreta la domanda, il telefono genera i fatti dalle offerte e dalle regole dell'app: non vengono inviati prezzi, lista, foto o posizione. Il Worker non registra le domande; disattivare anche i log/AI Gateway e verificare i termini del fornitore. Il piano Free è soggetto alla quota giornaliera; non attivare piani a pagamento senza consenso.

## Attivazione (account Cloudflare del titolare)
1. Accedere su https://dash.cloudflare.com/ e scegliere Workers Free.
2. Dalla cartella server/serena, autenticarsi con `npx wrangler login`, poi eseguire `npx wrangler deploy`. Non condividere token e non inserirli nel repository.
3. Controllare che GET /health restituisca service=Serena; provare POST /ask con JSON {"question":"Quale latte mi conviene?"}. Verificare che restituisca topic price/quality e product latte. Verificare rate limiting.
4. Solo dopo un test reale, aggiornare il file pubblico `serena-ai.json` nella radice di FoxTheVolpe97/packmix-beta con {"enabled":true,"endpoint":"https://NOME.DOMAINSUFFIX.workers.dev/ask","version":1}. Il client accetta solo HTTPS workers.dev, non redirect/URL arbitrari. Per fermare il servizio ripristinare enabled:false oppure disabilitare il Worker.
5. In Spesa Serena, Chiedi a Serena > Attiva IA online. Consenso revocabile. Nessuna installazione di modelli. Se la quota è esaurita o la rete non funziona, la guida locale resta attiva.

Nota: prima della vendita, informativa privacy completa del titolare e verifica compliance/quote del piano. Endpoint ancora non attivato finché non è disponibile l'account.

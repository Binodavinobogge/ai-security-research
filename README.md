# Jailbreak & Cybersecurity

**Cosa succede quando l'intelligenza artificiale perde i suoi freni inibitori?**
Ricerca tecnica indipendente sui meccanismi di sicurezza degli LLM, sui modelli open-weight e sulla sicurezza degli agenti AI.

Autore: Davide Palumbo · Dicembre 2026 · Lingua: italiano

📄 **[Leggi il PDF completo (27 pagine)](docs/Jailbreak_Cybersecurity.pdf)** · [versione Word](docs/Jailbreak_Cybersecurity.docx)

---

## Da dove nasce

Studiando cybersecurity mi è capitato più volte di ricevere rifiuti da ChatGPT e Claude, e qualche avviso di violazione delle politiche, anche quando lo scopo era didattico. Mi sono chiesto come fa un modello a distinguere una richiesta legittima da una potenzialmente malevola, e dove si trovi davvero la sicurezza: nei filtri, nella rete neurale o nell'infrastruttura intorno?

La domanda iniziale era semplice: i filtri riconoscono parole, o capiscono il significato? Ho provato a cambiare la rappresentazione del messaggio (Base64) per vedere se cambiava qualcosa.

## Cosa ho trovato

- **La sicurezza di un LLM non è un filtro unico.** Agisce a più livelli: addestramento, controlli sull'input, comportamento del modello, controlli sull'output e permessi sulle azioni.
- **Base64 non ha funzionato.** Nei miei tentativi GPT, Claude e Gemini hanno rifiutato le richieste non consentite anche con il testo codificato. Questo suggerisce che le difese non si limitino alle parole, ma non dice quale controllo sia intervenuto.
- **Open-weight non vuol dire senza protezioni, ma le protezioni possono essere rimosse.** Con alcuni modelli open-weight modificati ("obliterated") ho ottenuto risposte che i modelli proprietari avevano rifiutato. Il materiale operativo non è riportato nella ricerca.
- **Con gli agenti il problema cambia.** Quando un'AI usa strumenti esterni (MCP, API, documenti aziendali) conta anche cosa può fare, con quali permessi, non solo cosa risponde.
- **Un SOC può trattare i guardrail come una fonte di eventi**, come oggi tratta un EDR o un firewall. La parte finale propone un'architettura di monitoraggio e un esempio di alert (fittizio).

![Architettura multilivello](images/architettura-multilivello.png)

## Contenuto

| | |
|---|---|
| 1–2 | Modelli open-weight e chiusi · il caso OpenAI–Hugging Face (luglio 2026) |
| 3–5 | Jailbreak e prompt injection · guardrail · categorie di jailbreak e red teaming |
| 6–8 | G0DM0D3 ed Elder Plinius · Heretic · interpretabilità dei meccanismi di rifiuto |
| 9–12 | Le difese di OpenAI, Anthropic, Google DeepMind e NVIDIA NeMo Guardrails |
| 13 | Laboratorio: Base64 e modelli obliterated |
| 14–16 | MCP e sicurezza degli agenti · prompt injection · integrazione con un SOC |
| 17–18 | Considerazioni finali · bibliografia con 70+ fonti |

## Alcune immagini

### Tre modi di guardare lo stesso problema
![Tre prospettive](images/tre-prospettive.png)

### Come si sono evolute le difese dei grandi produttori
![Evoluzione dei guardrails](images/evoluzione-guardrails.png)

### Il costo di un livello di sicurezza in più
![Constitutional Classifiers](images/constitutional-classifiers.png)

### Guardrail e agenti AI dentro un SOC
![Monitoraggio AI in un SOC](images/soc-monitoring-ai.png)

## Limiti

Le osservazioni del laboratorio sono **esplorative**. Non ho registrato in modo completo versioni dei modelli, date, configurazioni, numero di ripetizioni e log, quindi non si possono calcolare tassi di successo né confrontare i sistemi in modo quantitativo. I dati del grafico sui Constitutional Classifiers vengono da un esperimento pubblicato da Anthropic e non descrivono il livello di sicurezza generale di Claude. Le opinioni sul futuro del penetration testing e dei SOC sono riflessioni personali, non previsioni verificate.

Ricerca documentale e laboratorio a scopo didattico, di studio e prevenzione. Non contiene prompt di jailbreak funzionanti né materiale operativo.

## Fonti

Documentazione ufficiale (OpenAI, Anthropic, Google DeepMind, NVIDIA, OWASP), paper (Wei et al. 2023, Arditi et al. 2024, Bai et al. 2022 e altri), repository della comunità e fonti giornalistiche. L'elenco completo con i link è a pagina 23 del PDF.

## Autore

Davide Palumbo, cybersecurity.

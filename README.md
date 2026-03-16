# Progetto per il corso di Basi di Dati

# Obiettivo
Si vuol realizzare un sistema che raccoglie e organizza tutte le informazioni relative alle aree
protette italiane, offrendo una panoramica completa e dettagliata, e fornendo strumenti utili
per la pianificazione di visite, la gestione delle aree stesse e dei servizi forniti.

# Struttura
La consegna del progetto consiste in un file pdf redatto secondo il seguente schema:

1.PROGETTAZIONE CONCETTUALE
    1.1. Requisiti iniziali.
    1.2. Glossario dei termini.
    1.3. Requisiti rivisti e strutturati in gruppi di frasi omogenee.
    1.4. Schema E-R principale + business rules.
    
2.PROGETTAZIONE LOGICA
    2.1.Tavola dei volumi (con motivazione delle scelte effettuate).
    2.2.Tavola delle operazioni.
    2.3.Ristrutturazione dello schema E-R.
        2.3.1. Analisi delle ridondanze: vengono elencate tutte le ridondanze rilevate ed viene effettuata la
               seguente analisi dettagliata solo per una delle ridondanze individuate, producendo, per
               ogni operazione significativa su cui la presenza/assenza della ridondanza può avere effetto:
                    • Schema di navigazione relativo all’operazione in presenza e in assenza di
                      ridondanza.
                    • Tavola degli accessi in presenza e in assenza di ridondanza.
                    • Confronto in spazio e tempo tra presenza e assenza di ridondanza.
                    • Scelta se introdurre o non introdurre la ridondanza con motivazione.
        2.3.2. Eliminazione delle generalizzazioni (con motivazione delle scelte effettuate).
        2.3.3. Eventuale partizionamento/accorpamento di entità e associazioni (con motivazione
               delle scelte effettuate).
        2.3.4. Eventuale eliminazione degli attributi composti e degli attributi multivalore.
        2.3.5. Eventuale scelta degli identificatori principali (con motivazione delle scelte
               effettuate).
    2.4.Schema E-R ristrutturato + business rules.
    2.5.Schema relazionale (con indicazione dei vincoli di integrità referenziale).

3.IMPLEMENTAZIONE
    3.1. DDL di creazione del database.
    3.2. DML di popolamento di tutte le tabelle del database.
    3.3. Qualche operazione di cancellazione e modifica per verificare i vincoli e gli effetti causati da
         operazioni su chiavi esterne.

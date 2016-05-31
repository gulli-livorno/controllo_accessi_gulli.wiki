![Logo GULLi](http://linux.livorno.it/sito/wp-content/uploads/2014/02/cropped-gulli_logo_1501.png)
#Controllo accessi
___Un progetto del Gruppo Utenti Linux di Livorno___

## Protocollo di comunicazione Arduino-PC

L'unità basata su Arduino ha il compito di rilevare gli accessi sia in entrata che in uscita dall'ambiente. L'unità deve quindi comunicare al PC i movimenti che sono stati rilevati. Il PC provvederà quindi alla registrazione ed a mostrare i dati. Nella versione attuale i dispositivi comunicano tramite una semplice linea seriale RS232. La progettazione della comunicazione fra i due dispositivi deve prevedere anche alcune conidzioni di errore. L'unità basata su Arduino è alimentata a batterie ed il suo funzionamento è piuttosto indipendente dal PC. Quest'ultimo potrebbe scollegarsi, spengersi o comunque perdere il collegamento con l'unità Arduino che nel frattempo continuerebbe il suo normale funzionamento.

![](https://github.com/gulli-livorno/controllo_accessi_gulli/blob/master/screenshots/conacc_system1.png)

La tabella di seguito definisce i messaggi scambiati fra le unità. I messaggi di risposta inclusi fra parantesi quadre sono opzionali, l'unità che riceve il msg potrebbe non usarli.

Tutti i messaggi sono preceduti da una marca temporale nel formato dd-mm-yyy hh:mm:ss. La data è separata dal comando da una virgola. I messaggi terminano con <CR> e <LF>, es:

`01-01-2004 12:34:56,IN 123<CR><LF>`

|Origine|Messaggio|Descrizione|Risposta|Descrizione|Note|
|-------|---------|--------------------|--------|-----------|----|
|Arduino|IN nnn |Rilevato uno o più ingressi. Il numero nnn è il numero di ingressi riconosciuti dall'ultimo ACKIN del PC.|[ACKIN xxx]|Messaggio ricevuto|Arduino dovrà aggiornare il contatore degli ingressi considerando il numero effettivamente registrato dal PC. Se il PC non inviasse l' ACKIN, Arduino continuerà ad inviare messaggi con un valore nnn incrementale|
|Arduino|OUT nnn |Rilevato una o più uscite. Il numero nnn è il numero di uscite riconosciute dall'ultimo ACKOUT del PC.|[ACKOUT xxx]|Messaggio ricevuto|Arduino dovrà resettare il contatore degli ingressi. Se il PC non inviasse l' ACKOUT, Arduino continuerà ad inviare messaggi con un valore nnn incrementale|
|PC|SETTIME dd-mm-yyy hh:mm:s|Impostazione dell'orologio dell'Arduino|ACK|Orologio impostato correttamente| Arduino non ha un orologio interno e non è necessario che Arduino  mantenga la data nel formato completo. Basta che PC mandi un *timestamp* tipo Unix ed Arduino lo aggiorni e lo ritrasmetta quando necessario. Questo semplifica molto la gestione.|
|PC|GETTIME|Lettura dell'orologio dell'Arduino|GETTIME dd-mm-yyy hh:mm:s|Ora corrente dell'Arduino| Arduino restituisce il valore aggiornato dello Unix *timestamp*|
|Arduino|UNAME sss|Messaggio di identificazione dell'unità inviato all'accensione|||GULLI-Controllo Accessi- Arduino v1.0|
|PC|UNAME sss|Messaggio di identificazione dell'unità inviato all'inizio del programma sul PC|||GULLI-Controllo Accessi- PC v1.0|


### Esempio di comunicazione fra le unità 
(la marca temporale è stata omessa per semplicità):

|Arduino|PC|Note|
|-------|------|----|
|UNAME,GULLI-Controllo Accessi- Arduino v1.0||Accensione (o reset) dell' Arduino|
||UNAME,GULLI-Controllo Accessi- PC v1.0|Accensione (o riavvio) del programma su PC|
|IN 001||Primo ingresso|
||ACKIN 001|Riconosciuto primo ingresso|
|IN 001||Nuovo ingresso|
||ACKIN 001|Riconosciuto nuovo ingresso|
|IN 001||Nuovo ingresso|
|IN 002||Nuovo ingresso|
|IN 003||Nuovo ingresso|
||ACKIN 003|Riconosciuti ultimi tre ingresso|
|IN 001||Nuovo ingresso|
|IN 002||Nuovo ingresso|
|IN 003||Nuovo ingresso|
|IN 004||Nuovo ingresso|
||ACKIN 002|Riconosciuti primi due ingressi, per qualche motivo i messaggi del 3° e 4° ingresso non sono stati ricevuti. Sono entrate quattro persone, 2 sono state riconosciute dal PC, il contatore interno dell'Arduino ricorda ancora 2 ingressi|
|IN 003||Nuovo ingresso, tre da riconoscere|
||ACKIN 003|Riconosciuti gli ultimi tre ingressi|

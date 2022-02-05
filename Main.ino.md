# main.ino
Codice con dentro tutte le parti per il movimento di Arduino

### calibraMotore()
Calibrazione della macchina. Spostiamo tutto avanti fino a che non si preme il pulsante di fine corsa. Detto questo riportiamo tutto indietro fino a che non premerà di nuovo il fine corsa opposto e quindi sappiamo partirà dal punto 0;0

### spostaOrigine()
Serve in sostanza per riposizionare i motori alla posizione x=0 y=0

### setup()
setta la velocita dei motori, imposta la posizione attuale dei motori a x=0 y=0, dichiara i pin dei bottoni, e chiama la funzione della calibrazione, e del sposta origine

### disegna()
fa muovere i motori in una determinata direzione per effettuare il disegno

### loop()
fa il richiamo di disegna()
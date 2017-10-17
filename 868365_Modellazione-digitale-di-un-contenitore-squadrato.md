# Modellazione digitale di un contenitore squadrato

## Barattolo

### 1. Impostare le foto

Prima di iniziare a modellare, è necessario impostare in maniera corretta le fotografie che useremo come riferimento:

- Creare un piano (piano001) di dimensioni 67x140 mm e impostare come bitmap la seguente foto tramite il material editor
https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/ref/868365_prospetto.jpg

- Creare un secondo piano (piano002) di dimensioni 67x67 mm e impostare come bitmap la seguente foto tramite il material editor
https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/ref/868365_pianta.jpg

- Spostare il piano002 al centro degli assi e ruotare il piano001 in modo da farlo diventare perpendicolare al piano xy (dopodiché, affiancare il piano001 al piano002)

- Clonare il piano001, ruotandolo intorno all'asse z di -90° in modo da avere due "pareti" con cui modellare. 

Il risultato così ottenuto dovrebbe essere questo: ![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/various/868365_PROVA01_%20INSERIMENTO%20IMMAGINI_1.png)

### 2. Cominciamo da un cilindro   

Per iniziare a modellare, creare al centro degli assi xy un cilindro con questi parametri:
- raggio= 33,5 mm
- altezza= 113 mm
- sides= 12

A questo punto, convertire il tuo cilindro in EditPoly , selezionare tutti gli spigoli paralleli all'asse z e cliccare su connect edges (questo per creare un nuovo spigolo che intersechi alla stessa altezza tutti gli spigoli  selezionati); in seguito muovere il nuovo spigolo orizzontale sull'asse z in modo che abbia z=105 mm.

Ripetere questa operazione altre tre volte in modo da avere degli spigoli orizzontali a: z=104; z=100; z=92

Dopodiché evidenziare gli spigoli come nella seguente immagine:![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/tutorial/868365_PROVA03_JAR_01%20dividi%20connect%20edges%20a%20varie%20altezze%20e%20evidenzia%20quella.png)

Dopo aver evidenziato i suddetti spigoli, scalarli sul piano xy prendendo come riferimento la foto retrostante
![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/tutorial/868365_PROVA03_JAR_02%20scala%20spigoli%20selezionati%20su%20piano%20xy.png)

Selezionare l'intero cilindro e attivando l'Angle Snap Toggle ruotare di 15° intorno all'asse z l'intera figura 
![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/tutorial/868365_PROVA03_JAR_03%20ruota%2015%20gradi%20con%20angle%20snap.png)

Selezionare tramite Polygon (sotto a Edit Poly) la base superiore del cilindro ed eliminarla.

### 3. Iniziamo a squadrare l'oggetto

Selezionare lo spigolo indicato nella seguente immagine... ![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/tutorial/868365_PROVA03_JAR_08%20mirrors%20not%20visible%20and%20select%20an%20%20edges.png)

...e cambiare le coordinate dello spigolo con X:-30,5mm ; Y:-30,5mm cliccando col tasto destro del mouse sull'icona del tool "Sposta"

Continuare cambiando le coordinate x e y anche dei due spigoli adiacenti come mostrato nelle immagini:
![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/tutorial/868365_PROVA03_JAR_11%20sposta%20secondo%20spigolo.png)
![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/tutorial/868365_PROVA03_JAR_12%20sposta%20terzo%20spigolo.png)

Creare adesso un primo mirror attraverso il comando Simmetry, posizionare lo specchio al centro delle assi xy e ruotare lo specchio intorno all'asse z in modo da specchiare l'angolo del cilindro modificato su uno dei due spigoli adiacenti a quello modificato.

Creare poi un altro mirror con un altro livello Simmetry, posizionare questo secondo specchio al centro delle assi xy e ruotarlo intorno all'asse z in modo da specchiare i due angoli modificati del cilindro (ottenuti dal passaggio precedente) sui restanti due spigoli in modo da avere quattro spigoli modificati su tutti gli angoli del cilindro come nella seguente immagine:
![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/tutorial/868365_PROVA03_JAR_06%20sistema%20gli%20specchi%20perpendicolarmente%20in%20modo%20da%20riflettere%20l'angolo%20che%20modifichi%20su%20tutti%20gli%20altri%20tre.png)

A questo punto, dopo aver selezionato tutto l'oggetto, cercare e cliccare "Xform" nel menù a tendina sotto Modifica.
![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/tutorial/868365_PROVA03_JAR_14%20select%20all%20and%20search%20for%20xform%20e%20poi%20clicca%20di%20nuovo%20su%20edit%20poly.png)

Trasformare l'oggetto così ottenuto in una Edit Poly.

### 4. Ultimi ritocchi

Selezionare tutti gli spigoli paralleli all'asse z che partono dalla base, cliccare su Connect e creare altri due spigoli orizzontali rispettivamente a z=3 e a z=7
![](https://github.com/ElenaSpinelli/labmod17_ex1/blob/master/img/tutorial/868365_PROVA03_JAR_16%20connect%20selezionando%20edges%202.png)

Selezionare poi tutti i vertici della base dell'oggetto e scalarli sul piano xy, facendo riferimento alle foto; poi fare lo stesso con la seconda fila di vertici dal basso.
![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/tutorial/868365_PROVA03_JAR_18%20seleziona%20vertici%20secondi%20pi%C3%B9%20in%20basso%20e%20scala%20su%20piano%20xy.png)

Selezionare l'intero oggetto e cliccare sul comando Shell sotto Modifica e impostare Outside=0 e Inside=5.

A questo punto basta aggiungere qualche spigolo orizzontale nei punti che vogliamo che rimangano più spigolosi e applicare il comando Turbosmooth all'oggetto, con valore 1.

Il barattolo è così finito.


## Tappo

### 1. Iniziamo da un cilindro

Nascondere il barattolo e sistemare le foto all'altezza del barattolo
![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/tutorial/868365_PROVA03_TAPPO_02%20abbassa%20foto.png)

Creare un cilindro, centrato sulle assi x e y (z=0) di raggio 33,5mm,  di altezza 37mm e di 12 sides e 3 cap segments.

Cliccare su Edit poly e selezionare tutti gli spigoli verticali, cliccare poi su Connect e creare 7 nuovi spigoli a:
- z=12
- z=13
- z=17
- z=18
- z=21
- z=26
- z=32

Cancellare la base del cilindro, selezionare poi Border, selezionare il bordo della base e clicca su Cap, in modo da avere una base non segmentata


### 2. Modelliamo con l'aiuto delle foto


Selezionare le due file di vertici più in basso e scalarle sul piano xy aiutandoti con le foto (nelle foto si vede la base bianca del tappo all'interno del barattolo)
![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/tutorial/868365_PROVA03_TAPPO_10%20seleziona%20ultime%20due%20file%20di%20vertici%20e%20rendi%20di%20nuovo%20visibili%20le%20foto%20con%20unhide%20by%20name.png)

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/tutorial/868365_PROVA03_TAPPO_11%20scala%20sul%20piano%20xy.png)

Ripetere poi l'operazione con altre due file di vertici
![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/tutorial/868365_PROVA03_TAPPO_12%20ripeti%20operazione%20con%20altre%20due%20file%20di%20vertici.png)

Ripetere l'operazione con le restanti file di vertici
![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/tutorial/868365_PROVA03_TAPPO_13%20ripeti%20operazione%20con%20un'altra%20file%20di%20vertici.png)

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/tutorial/868365_PROVA03_TAPPO_14%20ripeti%20operazione%20con%20un'altra%20file%20di%20vertici.png)

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/tutorial/868365_PROVA03_TAPPO_15%20ripeti%20operazione%20con%20l'ultima%20file%20di%20vertici.png)

Seleziona poi tutti i vertici sulla parte superiore del cilindro e muovili verso l'alto sull'asse z
![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/tutorial/868365_PROVA03_TAPPO_15%20seleziona%20vertici%20sopra%20e%20muovili%20sul'asse%20z.png)

### 3. Ultimi ritocchi

Selezionare l'intero oggetto e cliccare sul comando Shell sotto Modifica e impostare Outside=0 e Inside=5.

A questo punto basta aggiungere qualche spigolo orizzontale nei punti che vogliamo che rimangano più spigolosi e applicare il comando Turbosmooth all'oggetto, con valore 1.


La modellazione è così conclusa, basterà muovere il tappo sull'asse z in modo da non farlo coincidere con il barattolo.


# Modellazione digitale di un contenitore squadrato

### 1. Impostare le foto

Prima di iniziare a modellare, bisogna impostare in maniera corretta le fotografie che useremo come riferimento:

- Creare un piano001 (piano001) di dimensioni 67x140 mm e impostare come bitmap la seguente foto tramite il material editor
https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/ref/868365_prospetto.jpg

- Creare un secondo piano (piano002) di dimensioni 67x67 mm e impostare come bitmap la seguente foto tramite il material editor
https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/ref/868365_pianta.jpg

- Spostare il piano002 al centro degli assi e ruotare il piano001 in modo da farlo diventare perpendicolare al piano xy (dopodiché, affiancare il piano001 al piano002)

- Clonare il piano001, ruotandolo intorno all'asse z di -90 gradi in modo da avere due "pareti" con cui modellare. 

Il risultato così ottenuto dovrebbe essere questo: ![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/various/868365_PROVA01_%20INSERIMENTO%20IMMAGINI_1.png)

### 2. Si parte da un cilindro   

Per iniziare a modellare, creare al centro degli assi xy un cilindro con questi parametri:
- raggio= 33,5 mm
- altezza= 113 mm
- sides= 12

A questo punto, converti il tuo cilindro in EditPoly , seleziona tutti gli spigoli paralleli all'asse z e clicca su connect edges (per creare un nuovo spigolo che intersechi alla stessa altezza tutti gli spigoli da te selezionati); dopodiché muovi il nuovo spigolo orizzontale sull'asse z in modo che abbia z=105 mm

Ripeti questa operazione altre tre volte in modo da avere degli spigoli orizzontali a: z=104; z=100; z=92

Dopodiché evidenzia gli spigoli come nella seguente immagine:![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex1/master/img/tutorial/868365_PROVA03_JAR_01%20dividi%20connect%20edges%20a%20varie%20altezze%20e%20evidenzia%20quella.png)

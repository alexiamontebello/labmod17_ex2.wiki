### QUADRATI 35x35 (ELEMENTO SUPERIORE E INFERIORE)
- Seguendo le misure fornite dal sito Ikea, modelliamo un Box 35x17,5 (nella realtà il componente misura 35x35 ma utilizziamo la sua metà perché successivamente l'elemento verrà specchiato simmetricamente) con spessore 1,5 utilizzando le Standard Primitives

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/1.PNG)

- Selezioniamo il bordo inferiore del lato più lungo del rettangolo e con il comando Move lo spostiamo per ottenere il taglio a 45°

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/2.PNG)

- Inserire nove loops lungo il lato minore e raggrupparli a tre a tre 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/3.PNG)

- Successivamente inserire altri tre loops lungo lo spessore della figura, posizionati leggermente verso il basso; in questo modo i loops creati formeranno una griglia intersecandosi tra di loro 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/4.PNG)
![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/5.PNG)

- Nel quadrato che si viene a creare con l'intersezione dei loops, tracciare le diagonali unendo i vertici oppure utilizzare i comando Tasselate 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/6.PNG)

- Selezionare il vertice centrale e con il comando Chamfer creare un piccolo ottagono 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/7.PNG)

- Estrudere la faccia ottagonale appena creata 
- Selezioanre i bordi estremi della faccia ottagonale e rinpiccolirli con il comado Scale 
- Ripetere l'estrusione delle facce e il rinpicciolimento dei bordi alle estremità per altre tre volte, in questo modo si può ottenere il giunto "ondulato" che unisce i vari componenti del mobile 
- Inserire degli Swift Loops vicino al bordo dell'elemento, in modo che rimanga piano e non si arrotondi con l'applicazione del Turbosmooth 
- Per realizzare la scanalatura posizionata nella parte superiore inserire altri due loops vicino al giunto 
- Selezionare le faccie che non ci interessano e cancellarle con il tasto Canc 
- Dopo aver eseguito questo passagio utilizzare il comando Bridge per chiudere le faccie rimaste aperte 
- Realizzare un foro nella parte superiore, con il metodo già spiegato prima 
- Selezioanare la parte del mobile fin ora realizzata e con il comando Symmetry (Mirror) applicare una simmetria, in questo modo la parte fin ora realizzata verrà riprodotta in modo speculare, risparmiando tempo 
- Dopo aver unito automaticamente le parti muovendo il cursore di simmetria, realizzare un foro al centro del componente 
- Applicare il Turbosmooth 

### RETTANGOLI 35x70 (ELEMENTI LATERALI) 
- Seguendo le misure fornite dal sito ikea, modelliamo in Box 35x35 (nella realtà il componente misura 35x70 ma utilizziamo la sua metà perchè l'elemento verrà specchiato simmetricamente) con spessore 1,5 utilizzando le Standard Primitives
- Selezioniamo un bordo e con il comado Move lo spostiamo di +/- 1,50008, per ottenere il taglio a 45° 
- Inserire dodici loops disposti in orizzontale, raggruppati a quattro a quattro 
- Succesivamente inserire altri tre loops nelle facce dello spessore, posizionati leggermente verso il basso, in questo modo i loops creati formeranno una griglia intersecandosi tra di loro 
- Nei quadrati che si viengono a creare con l'intersezione dei loops, tracciare le diagonali unendo i vertici oppure utilizzare i comando Tasselate 
- Selezionare il vertice centrale e con il comando Chamfer creare un ottagono grande e uno piccolo, dopodichè unire le due figure cancellando vertici non necessari alla composizione con il comado Remove 
- Selezionando i vertici, modellare la figura con la forma del foro, spostandoli con il comando Move 
- Cancellare la faccia dei due ottagoni uniti per ottenere il buco 
- Ripetere l'operazione per gli altri due fori 
- Per realizzare la scanalatura posizionata nella parte superiore inserire altri due loops in orizzonatale vicino al foro, e un loop in verticale  
- Selezionare le faccie che non ci interessano e cancellarle con il tasto Canc 
- Dopo aver eseguito questo passagio utilizzare il comando Bridge per chiudere le faccie rimaste aperte 
- Inserire degli Swift Loops vicino ai bordi dell'elemento, in modo che rimanga piano e non si arrotondi con l'applicazione del Turbosmooth 
- Realizzare i fori nella parte superiore, con il metodo già spiegato prima 
- Selezioanare la parte del mobile fin ora realizzata e con il comando Symmetry (Mirror) applicare una simmetria, in questo modo la parte fin ora realizzata verrà riprodotta in modo speculare, risparmiando tempo 
- Dopo aver unito automaticamente le parti muovendo il cursore di simmetria, realizzare i fori al centro del componente 
- Applicare il Turbosmooth 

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

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/8.PNG)

- Selezionare i bordi estremi della faccia ottagonale e rimpiccolirli con il comando Scale 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/9.PNG)
![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/10.PNG)

- Ripetere l'estrusione delle facce e il rimpicciolimento dei bordi alle estremità per altre tre volte, in questo modo si ottiene il giunto "ondulato" che unisce i vari componenti del mobile 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/11.PNG)

- Inserire degli Swift Loops vicino al bordo dell'elemento, in modo che rimanga piano e non si arrotondi con l'applicazione del Turbosmooth 
- Per realizzare la scanalatura posizionata nella parte superiore inserire altri due loops vicino al giunto

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/12.PNG) 

- Selezionare le facce che non ci interessano e cancellarle con il tasto Canc
- Dopo aver eseguito questo passaggio utilizzare il comando Bridge per chiudere le facce rimaste aperte 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/13.PNG) 

- Realizzare un foro nella parte superiore, sopra la scanalatura appena realizzata. Creare una griglia con l'intersecarsi di sei loops e unire i vertici per creare delle diagonali; successivamente selezionare il vertice centrale e con il comando Chamfer realizzare un ottagono 
 
![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/14.PNG)

- Cancellare la faccia ottagonale con il comando Canc per realizzare il foro 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/15.PNG)

- Selezionare tutta la parte del mobile fin ora realizzata e con il comando Symmetry (Mirror) applicare una simmetria, in questo modo la parte fin ora realizzata verrà riprodotta in modo speculare, risparmiando tempo 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/16.PNG)

- Dopo aver unito automaticamente le parti muovendo il cursore di simmetria, realizzare un foro al centro del componente con il principio fin ora utilizzato 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/17.PNG)
![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/18.PNG)
![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/19.PNG)
![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/20.PNG)

- Applicare il Turbosmooth 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/21.PNG)

### RETTANGOLI 35x70 (ELEMENTI LATERALI) 
- Seguendo le misure fornite dal sito Ikea, modelliamo in Box 35x35 (nella realtà il componente misura 35x70 ma modelliamo solo la sua metà perchè successivamente l'elemento verrà specchiato simmetricamente) con spessore 1,5 utilizzando le Standard Primitives

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/22.PNG)

- Selezioniamo un bordo e con il comando Move lo spostiamo per ottenere il taglio a 45° 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/23.PNG)

- Inserire dodici loops disposti in orizzontale, raggruppati a quattro a quattro 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/24.PNG)

- Successivamente inserire altri tre loops nelle facce che rappresentano lo spessore del rettangolo, posizionati leggermente verso il basso, in questo modo i loops creati formeranno una griglia intersecandosi tra di loro 
- Nei quadrati che si vengono a creare con l'intersezione dei loops, tracciare le diagonali unendo i vertici oppure utilizzare i comando Tasselate 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/25.PNG)

- Selezionare il vertice centrale e con il comando Chamfer creare un ottagono grande e uno piccolo, in seguito unire le due figure cancellando vertici non necessari alla composizione con il comando Remove 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/26.PNG)

- Selezionando i vertici, modellare la figura con la forma del foro, spostandoli con il comando Move 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/27.PNG)

- Cancellare la faccia dei due ottagoni uniti per ottenere il buco 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/28.PNG)

- Ripetere l'operazione per gli altri due fori 
- Per realizzare la scanalatura posizionata nella parte superiore, inserire altri due loops in orizzontale vicino al foro, e un loop in verticale  

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/29.PNG)

- Selezionare le faccie che non ci interessano e cancellarle con il tasto Canc 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/30.PNG)

- Dopo aver eseguito questo passaggio utilizzare il comando Bridge per chiudere le facce rimaste aperte 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/31.PNG)

- Inserire degli Swift Loops vicino ai bordi dell'elemento, in modo che rimanga piano e non si arrotondi con l'applicazione del Turbosmooth 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/32.PNG)

- Realizzare i fori nella parte superiore, con il metodo già spiegato prima 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/33.PNG)
![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/34.PNG)
![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/35.PNG)
![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/36.PNG)
![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/37.PNG)

- Selezionare la parte del mobile fin ora realizzata e con il comando Symmetry (Mirror) applicare una simmetria, in questo modo la parte fin ora realizzata verrà riprodotta in modo speculare, risparmiando tempo 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/38.PNG)

- Dopo aver unito automaticamente le parti muovendo il cursore di simmetria, realizzare i fori al centro del componente 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/39.PNG)

- Applicare il Turbosmooth 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/40.PNG)

### SCHIENALE 
- Per realizzare la parte dello schienale creare un Box 32x68 con spessore 0,5 (ampiezza approssimata delle scanalature) utilizzando le Standard Primitives

### QUADRATO 32X32 (ELEMENTO CENTRALE)
- Modelliamo un Box 16x32 (nella realtà il componente misura 32x32 ma utilizziamo la sua metà perchè l'elemento verrà specchiato simmetricamente) con spessore 1,5 utilizzando le Standard Primitives

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/41.PNG)

- Inserire sei loops lungo il lato maggiore e raggrupparli a tre a tre, in corrispondenza più o meno dei fori realizzati al centro dei componenti laterali 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/42.PNG)
![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/43.PNG)

- Successivamente inserire altri tre loops nelle facce dello spessore, in questo modo i loops creati formeranno una griglia intersecandosi tra di loro 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/44.PNG)

- Nel quadrato che si viene a creare con l'intersezione dei loops, tracciare le diagonali unendo i vertici oppure utilizzare i comando Tasselate 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/45.PNG)

- Selezionare il vertice centrale e con il comando Chamfer creare un piccolo ottagono 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/46.PNG)

- Estrudere la faccia ottagonale appena creata 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/47.PNG)

- Selezionare i bordi estremi della faccia ottagonale e rimpiccolirli con il comando Scale 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/48.PNG)

- Ripetere l'estrusione delle facce e il rimpicciolimento dei bordi alle estremità per altre tre volte, in questo modo si può ottenere il giunto "ondulato" che unisce i vari componenti del mobile 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/49.PNG)

- Inserire degli Swift Loops vicino al bordo dell'elemento, in modo che rimanga piano e non si arrotondi con l'applicazione del Turbosmooth 
- Selezionare la parte del mobile fin ora realizzata e con il comando Symmetry (Mirror) applicare una simmetria, in questo modo la parte fin ora realizzata verrà riprodotta in modo speculare, risparmiando tempo 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/50.PNG)

- Dopo aver unito automaticamente le parti muovendo il cursore di simmetria, applicare il Turbosmooth 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/51.PNG)










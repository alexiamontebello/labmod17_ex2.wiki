![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/872634.PNG)
### COMPONENTE 152650
- Creare un ottagono utilizzando le Standard Primitives 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/152650/1.PNG)

- Selezionare i bordi perimetrali della faccia superiore dell'ottagono e rimpicciolirli con Scale
- Connettere tutti i vertici della faccia superiore in modo da creare le diagonali, e quindi una suddivisione
- Selezionare il vetrice al centro della faccia e creare un piccolo ottagono con il comando Chamfer (in questo modo quando andremo ad applicare il Turbosmooth non si formeranno n-gones sulla faccia caratterizzata dalle suddivisioni)
- Applicare degli Swift Loops vicino ai due bordi estremi della figura e a quello intermedio 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/152650/2.PNG)

- Dare uno spessore all'oggetto creato utilizzando il comando Shell
- Selezionando gli Edges che ci interessano di un solo spicchio dell'ottagono, creato con la precedente suddivisione, partendo dal centro fino ad arrivare all'estremità dell'oggetto, utilizzare il comando Connect per creare due loops in modo da ottenere il disegno di un quadrato sulla faccia laterale 
- Inserire ulteriori loops di supporto intorno al quadrato creato, in modo che i bordi non vengano arrotondati con l'applicazione del Turbosmooth 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/152650/3.PNG)

- Cancellare la faccia del quadrato creato per creare un foro 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/152650/4.PNG)

- Applicare il Turbosmooth 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/152650/5.PNG)

### COMPONENTE 152651
- Creare un ottagono utilizzando le Standard Primitives con uno spessore minimo 
- Inserire quattro loops intermedi (che partono dal centro all'estremità della figura), in modo da creare 5 suddivisioni interne 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/152651/1.PNG)

- Selezionare le facce al centro e cancellarle per ottenere un foro
- Unire con il comando Bridge i bordi superiori con quelli inferiori del foro appena creato 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/152651/2.PNG)

- Inserire degli Swift loops vicino alle quattro suddivisioni della figura create in precedenza, anche nelle facce interne del foro
- Per creare la conca dell'oggetto selezionare i vertici che ci interessano e spostarli verso il basso per creare la curva dell'oggetto, si parte dai vertici al centro per poi aggiungere gli altri man mano 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/152651/3.PNG)
![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/152651/4.PNG)

- Per modellare le due rientranze ai lati bisogna creare un sorta di griglia utilizzando gli Swift Loops che partono dal foro e finiscono ai bordi dell'oggetto (assicurarsi che gli Swift Loops vengano inseriti anche nella faccia sotto dell'ottagono) 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/152651/5.PNG)

- Una volta creata questa griglia che delimita le rientranze, cancellare le facce che ci interessano
- Unire la parte inferiore e quella superiore dell'ottagono con il comando Bridge dopo aver cancellato le facce 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/152651/6.PNG)

- Applicare il Turbosmooth

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/152651/7.PNG) 

### COMPONENTE 139435
- Creare un esagono utilizzando le Standard Primitives 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/1.PNG)

- Inserire un loop per dividere a metà il solido 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/2.PNG)

- Cancellare una metà dell'esagono 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/3.PNG)

- Estrudere per tre volte la faccia rettangolare posteriore, selezionando la faccia e utilizzando il comando Extrude 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/4.PNG)

- Inserire dei loops vicini ai due bordi estremi del solido creato
- Inserire due Swift Loops in posizione centrale per collegare tutti i segmenti orizzontali 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/5.PNG)

- Per realizzare il foro posteriore creare una sorta di griglia nel rettangolo centrale, formato con i due loops inseriti in precedenza, con il comando Tasselate o unendo i vertici del quadrato con le diagonali 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/6.PNG)

- Selezionare il vertice centrale e creare un piccolo ottagono con il comando Chamfer

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/7.PNG)

- Cancellare la parte che non ci interessa per ottenere un foro 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/8.PNG)

- Estrudere un grande rettangolo verticale selezionando la faccia inferiore di due dei tre rettangoli realizzati prima con il comando Extrude 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/9.PNG) 

- Creare sempre con l'uso dei loops il perimetro di due rettangoli verticali posizionati ai bordi di quello grande appena creato 
- Cancellare i due rettangoli creati

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/10.PNG)

- Rimpicciolire la faccia inferiore del solido con il comando Scale, in modo da creare una superficie inclinata

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/11.PNG)

- Inserire degli Swift Loops vicino a tutti i bordi, in questo modo quando verrà applicato il Turbosmooth la forma rimarrà invariata 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/12.PNG)

- Crare una fitta griglia di loops per realizzare la parte zigrinata

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/13.PNG)

- Selezionare in modo alterno un vertice si e uno no, per infine spostarli con il comando Move, ottenendo in questo modo l'effetto a zig-zag

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/14.PNG) 

- Inserire dei loops vicino a ogni segmento e bordo, in modo da non ottenere delle onde con l'applicazione del Turbosmooth 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/15.PNG)

- Realizzare la forma di un rettangolo inserendo dei loops nella parte inferiore della testina del componente

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/17.PNG)

- Estrudere la faccia creata, selezionando la faccia e utilizzando il comando Extrude 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/18.PNG)

- Selezionare i bordi inferiori del rettangolo appena creato e spostarli con il comando Move, in modo da riprodurre l'inclinazione creata in precedenza con l'altro elemento

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/19.PNG)

- Ripetere l'operazione appena eseguita, utilizzando un altro solido da posizionare sul rettangolo inclinato 
- Una volta terminati di posizionare gli elementi inclinati, selezionare i vertici interni (quelli che toccano il rettangolo inclinato) della griglia creata per la parte zigrinata e connetterli tra di loro, riproducendo il questo modo la griglia anche su i due elementi per mantenere una geometria pulita  

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/21.PNG)

- Applicare il Turbosmooth 

![](https://github.com/alexiamontebello/labmod17_ex2/blob/master/img/tutorial/Componenti/139435/22.PNG)



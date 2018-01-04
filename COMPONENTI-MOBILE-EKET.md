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



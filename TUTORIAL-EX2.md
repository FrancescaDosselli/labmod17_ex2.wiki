# creazione viti
Per modellare il mobile kallax di Ikea, sono partita dall creazione delle vite con un cilindro a base esagonale e successivamente ho usato un'elica dello stesso raggio, posizionandola poi perfettamente in centro. ![](https://raw.githubusercontent.com/FrancescaDosselli/labmod17_ex2/master/img/tutorial/tav%201.png)
Con edit poly ho trasformato il cilindro selezionando gli edge e con il comando cut ho ricalacato la spirale sulle facce dell'esagono. Poi l'ho modellata e ho usato il comando chamfer.
![](https://raw.githubusercontent.com/FrancescaDosselli/labmod17_ex2/master/img/tutorial/tav2.png)
Ho creato la spina di legno con un semplcie chamfer cylinder e l'ho modellato. ![](https://raw.githubusercontent.com/FrancescaDosselli/labmod17_ex2/master/img/tutorial/tav%203.png)
## struttura scaffale e buchi
Il mio scaffale era composto da 5 tavole di legno: due più lunghe e due più corte. Per crearle ho usato delle box e successivamente ho creato i buchi per l'inserimento delle viti: per fare questo ho creato svariati loop selezionando un bordo e usando i comandi ring e connect, così da creare un'interazione di linee che mi hanno permesso di ottenere una zona quadrata che ho rimpicciolito con inset e sulla quale ho creato grazie al comando geo poly una faccia ottagonale che poi ho bucato per ottenere la cavità.
![](https://raw.githubusercontent.com/FrancescaDosselli/labmod17_ex2/master/img/tutorial/tav4.png)
Nelle tavole più grandi il buco doveva attraversare tutto l'oggetto per cui l'ho realizzato sia sopra sia sotto e ho unito i bordi dei due buchi con il comando bridge. Nelle tavole piu corte ho invece ho realizzato una semplice cavità con il comando extrude e ho creato la faccia dal bordo estruso con il comando cup.
![](https://raw.githubusercontent.com/FrancescaDosselli/labmod17_ex2/master/img/tutorial/tav%205.png)




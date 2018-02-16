IMPORTAZIONE IMMAGINE

![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/spalla/Cattura1.importazione%20immagine%2C%20copia%2C%20disponi%20a%2090.PNG)
Inserisco le foto con viste frontale e laterale per modellare i pezzi con le giuste proporzioni.

SPALLE LIBRERIA
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/spalla/Cattura2.modellazione%20spalla%20libreria.PNG)
Descrivo il procedimento per la modellazione di questo pezzo che è il medesimo seguito per i successivi di cui si riportano le fotografie dei passaggi.
Prima di tutto creo un box seguendo le proiezioni ortogonali di ogni pezzo seguendo la fotografia. Sui lati del box applico il crease a 1.0
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/spalla/spalla%201%20posizionamento%20loops.png)
Successivamente posiziono i loop che mi servono per creare i fori. Per creare i fori ho bisogno di un quadrato suddiviso in altri 4 piccoli quadrati da due loop che lo tagliano a metà. In seguito congiungo i vertici del quadrato grande col centro e, selezionando il vertice al centro col comando chamfer creo il buco della dimensione desiderata.
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/spalla/spalla%20fori%20non%20completi.png)
In questo caso ho bisogno solamente di far rientrare il foro nel pezzo. Seleziono a questo punto la faccia ottagonale e la estrudo interiormente (-), dopodichè applico al bordo dell'ottagono sia interno che esterno (che col turbosmooth crea il foro) crease 1.0 per mantenermi rette le facce che circondano il foro anche applicando il turbosmooth.
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/spalla/spalla%202%20fori%20completi.png)
Qui ho invece bisogno di un foro che trapassa il pezzo. 
Seguo il procedimento descritto fino alla creazione con chamfer della faccia ottagonale.
Ripeto il procedimento dalla parte opposta del pezzo in modo tale che i due fori coincidano (aiutandoci con la vista wireframe).
Seleziono una volta create le due facce ottagonali da entrambe le parti e le cancello, dopodichè seleziono i lati dei due ottagoni, applico crease 1.0 e col comando bridge creo la connessione fra i due fori.
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/spalla/spalla%203%20turbo.png)
Infine inserisco dei loop di contenimento accanto ai loop che hanno generato il foro in modo da contenere la loro estesione nella topologia al momento dell'applicazione del turbo.
Nel caso in cui ci siano due o più pezzi uguali li creo con shift+trascino e creo delle iterazioni, in modo tale che se ne modifico uno posso modificare anche gli altri.
Questo è il risultato applicando il turbosmooth a 3 iterazioni.


BASE E PEZZO SOPRA

![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/base%20e%20parte%20sopra/Cattura%20pezzo%20sopra%20e%20sotto%202.PNG)
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/base%20e%20parte%20sopra/Cattura3.PNG)
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/base%20e%20parte%20sopra/Cattura4%20costruione%20base%20e%20chiusura%20superiore.PNG)
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/base%20e%20parte%20sopra/Cattura4%20foro%20fatto.PNG)
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/base%20e%20parte%20sopra/Cattura4.PNG)
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/base%20e%20parte%20sopra/Cattura5.PNG)

PIANO INTERNO ORIZZONTALE

![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/mensola%20interna%20orizzontale/Cattura5%20creazione%20mensole%20orizzontali.PNG)
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/mensola%20interna%20orizzontale/Cattura%206%20mensola%20orizz%20interna.PNG)
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/mensola%20interna%20orizzontale/Cattura7.PNG)
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/mensola%20interna%20orizzontale/Cattura8.PNG)

PIANO INTERNO VERTICALE

![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/mensola%20interna%20verticale/Cattura7%20mensole%20interne%20verticali.PNG)
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/mensola%20interna%20verticale/Cattura9%20%20mensola%20interna%20verticale.PNG)
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/mensola%20interna%20verticale/Cattura10.PNG)
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/mensola%20interna%20verticale/Cattura11.PNG)

PIANI INTERNI
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/mensola%20interna%20verticale/Cattura14.1.PNG)

COMPONENTE ACCESSORIO PEZZO 1
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/divisorio%20pezzo%201/Cattura%2014.1%20inizio%20modellazione%20divisorio.PNG)
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/divisorio%20pezzo%201/Cattura12%20divisorio.PNG)
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/divisorio%20pezzo%201/Cattura13.PNG)
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/divisorio%20pezzo%201/Cattura13.PNG)
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/divisorio%20pezzo%201/Cattura15.PNG)
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/divisorio%20pezzo%201/Cattura16.PNG)


COMPONENTE ACCESSORIO PEZZO 2
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/divisorio%20pezzo%202/divisorio%20minore1.png)
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/divisorio%20pezzo%202/divisorio%20minore2.png)
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/divisorio%20pezzo%202/divisorio%20minore2.png)
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/divisorio%20pezzo%202/Cattura17.PNG)

COMPONENTE ACCESSORIO ASSEMBLATO
![](https://github.com/martinacarozza/labmod17_ex2/blob/master/img/tutorial/divisorio%20pezzo%202/Cattura.PNG)
## Upute za instalaciju igre
1. Igre možete pronaći pomoću komande `apt-cache search games` koja će ispisati sve pakete koji u sebi sadrže riječ "games". Tijekom odabira treba pripaziti na opis paketa, jer neki paketi nisu igre. 
2. Nakon što pronađete igru koju želite instalirati, potrebno se je pozicionirati u datoteku `cd ~/src/catridges`. U toj datoteci je potrebno kreirati datoteku s nazivom odabrane igre `mkdir nazivIgre`. Zatim možete kopirati sadržaj iz neke već postojeće datoteke i zalijepiti u novu datoteku npr. `cp ~/src/catridges/freeciv/* nazivIgre`. 
3. U novoj datoteci (`cd nazivIgre`) potrebno je izmijeniti sadržaj Dockerfile dokumenta (`nano Dockerfile`), na način da se promijeni ime igre na liniji `RUN apt-get update && apt-get install -y nazivIgre`. Također potrebno je izbrisati thumbnail.png sliku - `rm thumbnail.png` (jer se radi o slici iz dokumenta koju smo kopirali) i preuzeti novu sliku naše igre. Za preuzimanje slike i postavljanje njezinog naziva možete koristiti komandu `wget -O nazivSlike.png linkSlike`.
4. Prethodne proces možete ponoviti za više igara od jednom.
5. Kada smo kreirali sve dokumente s novim igrama, potrebno se je pozicionirati u `cd ~/src` dokument i pokrenuti naredbu `sudo ./install.sh` koja će izraditi Docker slike novih igara. Sada bi igre trebale biti spremne za uporabu. Postoji mogućnost da za neke igre, kada se prvi puta pokreću, potrebno je više puta stvoriti instancu igre.

## Naziv igre: morris
Igra radi normalno, ali ima problem sa premalom rezolucijom ekrana. Kada se rezolucija u .json datoteci poveća, tijekom pokretanja javlja grešku Permission denied.
![image](https://user-images.githubusercontent.com/55455483/229839008-1228c984-3a87-4134-a887-b21016c422cd.png)

Kada se nekoliko puta osvježi stranica, igra proradi.

![image](https://user-images.githubusercontent.com/55455483/229839048-d226887f-2702-4201-a8bc-3d7063940b63.png)

## Naziv igre: wesnoth
Igra radi normalno, ali je usporena zbog slabih performansi poslužitelja.

![image](https://user-images.githubusercontent.com/55455483/229839171-5653ddc5-1148-4f13-9e33-9d4a9db559ec.png)

## Naziv igre: lskat
Igra radi normalno i nema nikakvih problema.

![image](https://user-images.githubusercontent.com/55455483/229839211-9fdce520-5726-4159-afda-52af3f7682de.png)

## Naziv igre: overgod
Igra radi normalno i nema nikakvih problema tijekom igranja. Font ima loš dizajn pa je teško čitljiv.

![image](https://user-images.githubusercontent.com/55455483/229839252-0043e268-b499-4222-aa11-45eb9efc360e.png)

## Naziv igre: kubrick
Igra radi normalno, ali je usporena tijekom rotacije kocke zbog slabih performansi poslužitelja.

![image](https://user-images.githubusercontent.com/55455483/229839295-c61c9503-33ef-48f4-b89f-f709a08c96e4.png)

## Naziv igre: wesnoth
Igra radi dobro, ali je usporena zbog slabih performansi poslužitelja.

![Snimka zaslona 2023-06-07 145949](https://github.com/AILab-FOI/PRRI-laGGer2023/assets/55455483/1caafeba-524b-4821-8231-30fba83cdbbd)

## Naziv igre: granatier
Igra radi normalno i nema nikakvih problema.

![image](https://user-images.githubusercontent.com/55455483/229839342-7fb569ef-64fa-4d7b-9693-92b452b27a16.png)


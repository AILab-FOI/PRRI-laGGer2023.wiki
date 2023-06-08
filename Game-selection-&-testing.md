## Lokacija patrona video igara
Sve datoteke koje su potrebne za instalaciju video igre se nalaze u datoteci catridges na putanji /home/lagger/src/catridges. Svaka datoteka video igre se sastoji od 3 dokumenta catridge_template.json, Dockerfile i thumbnail.png. Pomoću dokumenta Dockerfile možemo odrediti koja igra će se instalirati na Docker Image, te postaviti varijablu okoline PATH da uključuje vrijednost /usr/games/. Thumbnail.png je slika igre koja će predstavljati igru na listi mogućih igara. Nakon pokretanja skripte install.sh sve igre koje se nalaze u datoteci catridges će se preuzeti iz repozitorija paketa i instalirati na Docker Image. 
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

![image](https://user-images.githubusercontent.com/55455483/229839321-de15ba52-ba20-466b-a6ce-d9110daace1b.png)

## Naziv igre: granatier
Igra radi normalno i nema nikakvih problema.

![image](https://user-images.githubusercontent.com/55455483/229839342-7fb569ef-64fa-4d7b-9693-92b452b27a16.png)
## Osvrt na testiranje igara
Isprobano je preko 15 igara iz repozitorija paketa, ali se samo 6 igara može igrati na nekoj zadovoljavajućoj razini. Neke igre se ne žele ni pokrenuti, neke imaju problema s kontrolama, a neke se pokrenu i ne radi interakcija sa sučeljem. Većina igara koje su prošle na testu imaju poteškoća sa performansama sustava. Neke igre imaju problema s rezolucijom, odnosno odsječen je dio ekrana, a kada se promjeni njihova rezolucija u catridge_template.json dokumentu, problem nestaje, međutim tijekom pokretanja se javlja greška o nedozvoljenoj rezoluciji (koja vjerojatno usporava pokretanje same igre). 

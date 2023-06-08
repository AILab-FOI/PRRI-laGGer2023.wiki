### Opis
Garbage collection je mehanizam koji omogućuje automatsko gašenje igara nakon zatvaranja prozora ili perioda neaktivnosti. Program prati događaje zatvaranja prozora/tabova igre i ažurira vremensku oznaku posljednje aktivnosti. Nakon određenog vremena neaktivnosti, program pokreće postupak gašenja igre. To poboljšava učinkovitost sustava i oslobađa resurse.

### Koraci
1. Praćenje događaja prozora/tabova: Program prati događaje zatvaranja prozora ili gubitka fokusa prozora/tabova igre.
2. Ažuriranje vremena posljednje aktivnosti: Program ažurira vremensku oznaku posljednje aktivnosti nakon zatvaranja prozora ili gubitka fokusa.
3. Pokretanje tajmera: Program pokreće tajmer koji broji neaktivno vrijeme nakon ažuriranja vremena posljednje aktivnosti.
4. Provjera neaktivnosti: Periodično se provjerava vrijeme posljednje aktivnosti igara.
5. Gašenje igre: Za neaktivne igre, program šalje zahtjev za gašenje instance igre na serveru.
6. Upravljanje više sesija: Program pravilno upravlja više otvorenih sesija igara.
7. Održavanje stanja: Program održava podatke o otvorenim igrama i njihovim vremenima posljednje aktivnosti.

### Prednosti
- Poboljšava učinkovitost sustava i oslobađa resurse.
- Automatski gasi igre nakon zatvaranja prozora ili perioda neaktivnosti.
- Prilagodljiv tajmer za definiranje vremena neaktivnosti.

### Primjena
- Streaming platforme za igranje igara.
- Upravljanje više igračkih sesija.
- Optimizacija resursa sustava.

Još se treba do kraja implementirati i postaviti na GitHub!

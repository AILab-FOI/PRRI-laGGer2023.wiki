# Kratko o sustavu
Login sustav se sastoji od PostgreSQL baze podataka koja sadrži korisnička imena i lozinke registriranih korisnika. Kreiran je poseban **Flask** server koji upravlja registracijom i prijavom.
 
Server se nalazi u `login` mapi.
U toj mapi se još nalazi i posebna `setup_login.sh` skripta koja posatavlja bazu podataka i ostale stvari kako treba.
Ako skripta ne radi potrebno je ručno postaviti bazu. Za to su kreirane instrukcije u `README-workflow.txt`.

Kada se korisnik prijavi prikazuje mu se glavni ekran s popisom igara. Korisnik sada ima i sesiju koja je implementirana korištenjem "cookie"-a i **redis** baze podataka. U redis se pohranjuje nasumično generirani string koji služi kao ključ koji se povezuje s korisničkim imenom. Taj string se generira svaki put kada se korisnik prijavi. To se koristi kroz cijeli sustav tako da korisnik ne može izmijeniti svoje ime da se pravi kao neko drugi.

# Implementacija
## Server za autentifikaciju

Server ima tri "endpoint"-a. `/login`, `/user_registration` i `/check_login`.
* `/login` prikazuje stranicu gdje korisnik upisuje svoje podatke za prijavu.
* `/user_registration` prikazuje stranicu gdje korisnik upisuje podatke da se registrira.
* `/check_login` se koristi da se provjere podaci za prijavu koje je korisnik upisao.

## Integracija s video i chat sobama
Kad korisnik kreira instancu igre kreiraju se dvije poveznice.
Prva poveznica je za onoga koji je kreirao instancu igre, a druga za dijeljenje da ostali korisnici mogu gledati kako prvi igra.
Druga poveznica se zapravo kreira kao novi "endpoint" na serveru gdje se onda kreira poseban URL koji je sličan prvome i onda se napravi preusmjeravanje na taj URL. Taj URL sadrži sve podatke poput korisničkog imena(koje se dohvati iz redis-a uz pomoć "cookie"-a), ID-a sobe i sl.

Dalje se ti podaci iz URL-a koriste u video i chat sobama da se korisnik spoji na točne sobe i s točnim korisničkim imenom.



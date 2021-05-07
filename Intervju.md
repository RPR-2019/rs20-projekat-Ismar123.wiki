1.Kako cu razgraničiti izbore tj. da li radim na državnom ili opštinskom nivou?
2.Da li treba da posjeduje polje za ime prezime ličnu kartu?
3.Da li  korisnički prozor treba posjedovati dva izborna polja gdje jedan sadrži stranke koje bi trebale biti izglasane a drugo izborno polje kanditate vezane za te stranke?
4.Da li korisnički prozor treba da posjeduje polje koje sadrži državu iz koje korisnik glasa?
5.Da li korisnički prozor treba da posjeduje dugmadi tipa završi koji u slučaju pogrešnog unosa dodaje novi prozor gdje zahtjeva pravi unos ili dugmad tipa izađi ili završi koji izlazi iz korisničkog prozora?
6.Da li glavni korisnički prozor ili neki prozor prije glavnog treba da sadrži neka pravila glasanja i ako korisnik shvati pravila pritisne dugmad dalje koji vodi do samog glavnog prozora glasanja i također dodao bi novo dugme pravila da korisnik u svakom trenutku može da se podsjeti kako ide glasanje?
7.Da li je okej da nakon prozora gdje su pravila bude prozor vezan za podatke korisnika tj. ime, prezime, lična karta, država iz koje se glasa itd i da taj prozor posjeduje validaciju i zahtjeva ispravno unosenje?
 8.Ovaj prozor bi kao i prošli imao dugme sa opcijom dalje koji bi u slučaju ispravnog unosa vodio ga prozoru za glasanje dok bi u slučaju nepravilnog unosa vodio ka alert prozoru?
9.Da li moj projekat treba da sadrži neke elemente vezane za baze tj. admina i običnog korisnika i da li da aplikacija treba da pamti unose korisnika radi statistike tj. koliko je neki kandidat izglasan i koji je korisnik za kojeg kandidata glasao?
PS. Ovo je samo šturo opisano, naravno neke dodatke bi dodao naknadno.

### Odgovori na pitanja

1. Nije tačno definisano na šta se trebate ograničiti. Odaberite jedan nivo ili uvedite oba.
2. Da, lični podaci za identifikaciju glasača su neophodni.
3. Da, neka aplikacija funkcioniše slično kao i glasački listići.
4. Da, obavezno je unijeti podatak države iz koje se glasa.
5. Omogućite korisnicima poništavanje pogrešnog izbora ili odustajanje od glasanja.
6. Da, poželjno je korisnicima opisati na koji način se glasa, objasniti sva pravila kako bi njihovi glasovi bili validni. Kada korisnik već uđe u prozor na kojem se glasa, omogućite mu da klikom na neki button unutar tog prozora ima kraći opis pravila.
7. Da.
8. Poželjno je prikazati alert ako je neki od podataka nevalidan.
9. Projekat mora imati bazu podataka koja sadrži sve informacije i o kandidatima i o glasačima, kako bi se glasovi mogli prikupiti. 

Nakon analize postojećih rješenja za praćenje napretka u fitnessu, primijetili smo da trenutno ne postoji besplatna, ali ni kvalitetna plaćena verzija koja bi kvalitetno zadovoljila potrebe korisnika, zbog čega smo osmislili ideju za GYM Progress Tracker.  

Omogućili bi praćenje napretka u teretani te pružali korisnicima intuitivne i personalizirane funkcionalnosti, s posebnim fokusom na progressive overload i RPE skalu. Progressive overload je ključan princip u teretani jer osigurava kontinuiran napredak u snazi i mišićnoj masi. Povećavanjem težine, broja ponavljanja ili intenziteta vježbi, tijelo se stalno prilagođava većim opterećenjima, što vodi do boljih rezultata. Praćenjem RPE skale te progressive overload-a kroz našu aplikaciju, korisnici bi mogli precizno vidjeti gdje napreduju i identificirati područja koja trebaju dodatno razmatranje u vezi plana treninga. Ovakav uvid omogućava planiranje budućih treninga s ciljem optimizacije rezultata.  
Korisnicima bi bio omogućen upload slike barkoda i pomoću vanjskog servisa dohvatiti informacije o makronutijentima i kalorijama neke namirnice kako bi lakše bilježili dnevni unos. 

Postojale bi tri razine korisnika (za svaku je potrebna registracija i autorizacija putem OAuth 2.0 standarda): **obični korisnik**, **privatni trener** i **administrator**.  


## Funkcionalnosti po tipu korisnika: 

Obični korisnik: 

* Pri prijavi u aplikaciju korisnik unosi svoje trenutne osobine (kilaža, visina, ...) te svoje ciljeve.

* Postavljanje trening plana: Kreiranje plana treninga s brojem serija, ponavljanjima i RPE (Rate of Perceived Exertion) brojem za svaku vježbu. 

* Praćenje napretka (progressive overload): Korisnik može pregledavati svoj napredak po tjednima te dobiti uvid u povećanje težina kroz vrijeme na svakoj zasebnoj vježbi.  

* Tutorijali za vježbe: Vježbe dolaze sa detaljnim opisom izvođenja. 

* Praćenje treninga uživo: Za vrijeme treninga, korisnik može unositi rezultate (količina podignute težine, broj ponavljanja, RPE), uz opciju pokretanja timera za odmor između serija. 

* Praćenje kalorija i makronutrijenata: Korisnik može unositi dnevne obroke i pratiti unos kalorija i makronutrijenata (Slično aplikaciji MyFitnessPal). 

* Postavke korisničkog računa: Uređivanje osobnih podataka (npr. težina, visina) i praćenje statistike o napretku u odnosu na zadane ciljeve u početku.

* Analitika osobnog napretka: Detaljni grafovi i statistike o napretku korisnika (smanjenje/kilaže ovisno o cilju, progressive overload, ...) 

* Klijent ima opciju angažiranja privatnog trenera
* Ukoliko je u suradnji sa privatnim trenerom-om ostavljanja recenzije o njemu
* Za vrijeme suradnje sa privatnim trenerom klijent ostavlja dojme o treningu koji mu je zadao trener, ima pristup kroz kalendar unaprijed definiranim obrocima zadanih od trenera, ostavljanja ključnih informacija o provedenom danu ( kako se osjecao tokom dana, da li je kvalitetno spavao, da li je zadovoljan s prehranom, da li mu je hrana ukusna)
*Ostavljanje recenzije o treningu svom treneru. Klijent nakon odrađenog treninga ima mogućnost ostaviti poruku svom treneru

Privatni trener: 

* Uređivanje planova treninga za klijente: Trener može kreirati ili prilagoditi planove treninga za svakog klijenta posebno. 

* Uređivanje prehrambenih planova: Trener može klijentima dodijeliti individualne planove prehrane s preporučenim obrocima i unosom kalorija. 

* Praćenje napretka klijenata: Trener ima uvid u napredak svakog klijenta po treninzima i prehranama. 

* Uređivanje ciljeva klijenta: Trener može postaviti ciljeve za svoje klijente (npr. smanjenje težine, povećanje mišićne mase) i prilagođavati planove kako bi im pomogao da ih ostvare. 

* Summary od klijenata Trener nakon svakog klijentovog odradenog treninga dobije summary o treningu.Na kraju svakog dana klijent ima opciju napisati privatnom treneru kako je spavao, kako se osjecao u toku dana, ... Trener dobiva takoder summary kako je jeo klijent te da li on voli tu hranu itd.
* Promoviranje sebe putem aplikacije

Admin aplikacije: 

* Upravljanje vježbama: Admini mogu dodavati nove vježbe ili odobravati prijedloge korisnika za dodavanje vježbi koje još nisu u bazi podataka (korisnik uvijek ima opciju dodavanja vježbe u svoj dio aplikacije te admin ima opciju njegovu dodanu vježbu dodati svim korisnicima). 

* Kreiranje predefiniranih planova treninga: Admin može dodavati unaprijed definirane planove koje korisnici mogu koristiti kao osnovu za svoje treninge. 

* Moderacija sadržaja: Upravljanje sadržajem aplikacije, poput odobravanja ili odbijanja prijedloga za nove vježbe. 

## Nefunkcionalni zahtjevi:
* Performanse - vrijeme odziva na upite unutar aplikacije
* Dostupnost - Deploy aplikacije s updejtovima (CI/CD , Github Actions)
* Enkripcija podataka -(HTTPS, SSL/TLS) 
* Autentifikacija (OAuth2.0)
* Autorizacija - Osigurati da korisnici imaju pristup samo podacima i funkcionalnostima za koje su ovlašteni.
* Responzivni dizajn - Aplikacija treba biti optimizirana za različite veličine ekrana (desktop, tablet, mobitel).
* Internacionalizacija - Pravilno rukovanje različitim formatima datuma, vremena i brojeva.
* API kompatibilnost - Pravilna kompatibilnost api-a za dobivanje makronutrijenata, kalorija te ostalih bitnih stvari o svakoj namirnici
* GDPR - Osigurati usklađenost s GDPR regulativama, uključujući pravo na zaborav i prenosivost podataka.
* Zaštita osobnih podataka- Implementirati stroge kontrole pristupa osobnim podacima korisnika.
* Centralizirani logging - Implementirati centralizirani sustav za prikupljanje i analizu logova.
* Vrijeme učitavanja stranice - Početna stranica treba se učitati unutar 3 sekunde na prosječnoj mobilnoj vezi (3G).
* Optimizacija resursa: Implementirati lazy loading za slike i druge teške resurse.
* File Upload - Amazon S3
* Slanje email-a
* Potvrda tocnosti upisanog e-maila.



# Tehnologije
Ovo su najbitnije tehonolgoije koje ce se koristit. Naravno da ovdje nisu navedene sve nego samo one kljucne.

## Frontend
* NextJS
* Tailwind
* shadcn/ui

## Backend
* JavaSpring 
* Ebean ORM
* Spring Security

## Ostalo
* Amazon S3
* VPS
* Github Actions
* PostgreSQL
* Git
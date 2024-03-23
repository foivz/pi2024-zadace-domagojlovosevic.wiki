## 3.1. Funkcionalni zahtjevi


Identifikator | FZ-01
-- | --
Zahtjev | Aplikacija će svakom tipu korisnika omogućiti pristup čitavom voznom redu.
Obrazloženje | Nakon što u aplikaciji korisnik pritisne dugme sa nazivom “Vozni red” korisnik će vidjeti čitav vozni red autobusa za sve stanice te će moći pretraživati vozni red po stanicama.
Način provjere | Pokušaj pristupa voznom redu u aplikaciji.
Prioritet | 1
Izvor/Porijeklo | Gradski prijevoz Varaždin (u nastavku poduzeće)



Identifikator | FZ-02
-- | --
Zahtjev | Aplikacija će korisnicima (putnicima) omogućiti kupovinu karata.
Obrazloženje | Pristupom aplikaciji, u njenoj će navigaciji biti prominent stavka “kupovina karte”. Pritiskom na nju korisnik će otići na zaslon koji mu omogućuje kupovinu karte.
Način provjere | Korisnik kupuje kartu te ju dobiva na korištenje.
Prioritet | 1
Izvor/Porijeklo | Poduzeće



Identifikator | FZ-03
-- | --
Zahtjev | Aplikacija će putnicima omogućiti beskontaktnu ovjeru karte u autobusu.
Obrazloženje | Putnici će pri ulasku u autobus u aplikaciji otvoriti kartu te će ju na ulasku u autobus skenirati.
Način provjere | Aplikacija će provjeravati broj karte sa identifikatorima prodanih karata u bazi podataka te će se na temelju toga moći prepoznati eventualni pokušaj prevare.
Prioritet | 1
Izvor/Porijeklo | Poduzeće



Identifikator | FZ-04
-- | --
Zahtjev | Aplikacija će korisniku tipa vozač omogućiti praćenje popunjenosti vozila.
Obrazloženje | Budući da će putnici na ulasku u autobus morat kupiti kartu ili ju verificirati, vozač će moći pratiti popunjenost vozila i sukladno tome ne uzimati nove putnike ako je to potrebno.
Način provjere | Aplikacija koristi podatke o verifikaciji karata i na dashboard vozači prikazuje broj putnika u autobusu naspram kapaciteta.
Prioritet | 2
Izvor/Porijeklo | Poduzeće


Identifikator | FZ-05
-- | --
Zahtjev | Aplikacija će vozaču omogućiti da sjedište obavijesti o kvaru.
Obrazloženje | Vozač će u svakom trenutku tijekom vožnje moći na pametnom dashboardu pritisnuti dugme sa natpisom “izvijesti o kvaru” koje će mu ponuditi nekoliko izbora kako bi dodatno informirao sjedište (backoffice) i kakvoj vrsti poteškoće se radi. No s obzirom na potrebu za visokom razinom sigurnosti, ova funkcionalnost će biti moguća samo ako autobus miruje.
Način provjere | Backoffice dobija notifikaciju na interaktivnoj karti (koju koriste za praćenje cijele flote) da je određeni autobus u kvaru.
Prioritet | 2
Izvor/Porijeklo | Poduzeće


Identifikator | FZ-06
-- | --
Zahtjev | Aplikacija će korisnicima omogućiti prijavu
Obrazloženje | Korisnik unosi email i lozinku te ga aplikacija autorizira sukladno tipu korisnika (putnik, vozač ili administrator)
Način provjere | Prilikom unosa podataka u input polja, aplikacija uspoređuje unesene podatke sa onima u bazi i sukladno tome autorizira korisnika.
Prioritet | 1
Izvor/Porijeklo | Poduzeće


Identifikator | FZ-07
-- | --
Zahtjev | Aplikacije će korisniku putniku omogućiti izračun trajanja putovanja za uneseno mjesto polaska i dolaska.
Obrazloženje | Vrlo slično kao primjerice Google Maps, korisnik će u aplikaciju moći unjeti mjesto polaska (ili podijeliti svoju trenutnu lokaciju) te destinaciju na koju želi ići. Te će mu aplikacija prikazati autobusnu liniju kojom treba ići, stanicu sa koje treba poći, vrijeme polaska autobusa te ukupno trajanje putovanja.
Način provjere | Aplikacija bi korisniku trebala prikazati prethodno navedene podatke te ga usmjeravati kroz putovanje.
Prioritet | 1
Izvor/Porijeklo | Poduzeće



Identifikator | FZ-08
-- | --
Zahtjev | Aplikacija će korisnicima iz backoffice-a (administratorima) omogućiti praćenje uživo određenog autobusa na karti prema njegovom ID-u.
Obrazloženje | Administratori će u samo nekoliko klikova moći vidjeti trenutnu lokaciju određenog vozila, podatke o vozaču, količinu goriva u rezervoaru, rutu kojom vozi, popunjenost te eventualne obavijesti od vozača
Način provjere | Aplikacija bi nakon unosa identifikatora autobusa morala prikazati njegovu lokaciju na karti te osnovne informacije.
Prioritet | 2
Izvor/Porijeklo | Poduzeće

## 3.2. Dinamika realizacije zahtjeva

U inicijalnoj će verziji biti uključene funkcionalnosti pokrivene sljedećim zahtjevima:

1. FZ-01: Aplikacija će svakom tipu korisnika omogućiti pristup čitavom voznom redu.
2. FZ-02: Aplikacija će korisnicima (putnicima) omogućiti kupovinu karata.
3. FZ-03: Aplikacija će putnicima omogućiti beskontaktnu ovjeru karte u autobusu.
4. FZ-06: Aplikacija će korisnicima omogućiti prijavu.
5. FZ-07: Aplikacije će korisniku putniku omogućiti izračun trajanja putovanja za uneseno mjesto polaska i dolaska.

Dok će u idućoj verziji biti pokriveni ostali funkcionalni zahtjevi.
# VaraždinBus
## Informacije o projektu

VaraždinBus je aplikacija koja će povisiti razinu kvalitete usluge javnog gradskog prijevoza u Varaždinu. To će postići automatizacijom nekih od ključnih aktivnosti koje se javljaju u toj djelatosti. Neke od planiranih mogućnosti koje će ponuditi svojim korisnicima su:
* praćenje trenutne lokacije autobusa
* pregled vremena dolazaka i polazaka autobusa sa svake stanice
* pregled svih linija i njihovih stanica
* online kupovinu karata

## 1. Uvod
### 1.1. Svrha

Dokument Specifikacije Zahtjeva Softvera (Software Requirements Specification) izrađen je s ciljem pružanja jasne i strukturirane dokumentacije koja opisuje funkcionalne i nefunkcionalne zahtjeve za razvoj softverskog rješenja za digitalizaciju poslovanja Gradskih autobusa Varaždin. Ovaj dokument služi kao osnova za sporazum između naručitelja i razvojnog tima u vezi sa specifikacijama softverskog proizvoda te kao temelj za daljnji dizajn i implementaciju rješenja. Dokument je primarno namijenjen projekt menadžerima, dizajnerima softvera, programerima, test inženjerima i drugim ključnim dionicima projekta uključenim u razvoj i implementaciju, kao i predstavnicima naručitelja zaduženim za odobravanje zahtjeva i praćenje napretka projekta. 

### 1.2. Opseg

Kako je prethodno spomenuto, cilj projekta razvoja ove aplikacije je modernizirati korištenje javnog gradskog prijevoza u Varaždinu digitalizacijom istoga. To prvenstveno, sa strane putnika odnosno građana, uključuje mogućnost online kupovine karata, praćenja reda vožnje, praćenja vremena dolazaka i polazaka autobusa na određenoj stanici te beskontaktnog ovjeravanja karte u autobusu. Na taj način planiramo smanjiti gužve, povećati točnost i transparentnost ali i ostvariti značajne financijske uštede za poduzeće. 

Sa strane gradskog poduzeća, aplikacija će omogućavati konstantno praćenje prometa putnika, informiranost o eventualnim kašnjenjima te poteškoćama u prometu ali i učinkovitiju organizaciju. Menadžment će dobivati podatke sa terena što će im omogućiti donošenje odluka o eventualnim promjenama rasporeda vožnje kako bi se ostvarila maksimalna učinkovitost uz najvišu moguću razinu točnosti pri najnižim cijenama.

### 1.2. Definicije, akronimi i skraćenice

* GDPR: (General Data Protection Regulation) - Uredba Europske unije koja regulira zaštitu podataka i privatnost građana EU koja je važna za gotovo svaki IT projekt, a daje smjernice za korištenje privatnih podataka korisnika 
* SRS: (Software Requirements Specification) - Dokument koji definira zahtjeve i specifikacije softverskog rješenja. 
GPS: (Global Positioning System) - Satelitski sustav za određivanje geografske lokacije koji će biti korišten za lociranje autobusa kao i stanica. 
* API: (Application Programming Interface) - Skup definiranih pravila i protokola koji omogućuju interakciju između softverskih aplikacija. * DMBS: (Database Management System) - Sustav upravljanja bazama podataka. 
* TCP: (Transmission Control Protocol) - Protokol za pouzdanu prijenos podataka preko interneta. 
* NFC: (Near Field Communication) - Tehnologija kratkog dometa za bežičnu komunikaciju između uređaja. Na ovome će projektu ona biti utilizirana za omogućaanje beskontaktnog plaćanja te validiranja kupljene autobusne karte u autobusu. 
* IC: (Integrated Circuit) - Integrirani krug, elektronički sklop na čipu koji će biti korišteni u čitačima karata.

### 1.4. Reference

* Google Maps API SDK - https://console.cloud.google.com/apis/library/maps-android-backend.googleapis.com?project=forte-solar
* Google Wallet API - https://developers.google.com/wallet
* Varaždinski Buseki - https://varazdin.hr/gradski-buseki/

### 1.5. Struktura dokumenata

**Poglavlje 2** se bavi općenitim opisom projekta, što uključuje: perspektivu proizvoda, funkcije, karakteristike korisnika, ograničenja, pretpostavke i ovisnosti o projektu te ostale bitno informacije i šire perspektive.

**Poglavlje 3.** opisuje funkcionalne zahtjeve te dinamiku njihove realizacije.

**Poglavlje 4.** opisuje nefunkcionalne zahtjeve.

A **poglavlje 5.** opisuje skice zaslona.


## 2. Općeniti opis

### 2.1. Perspektiva proizvoda

Softversko rješenje VaraždinBus predstavlja autonomno rješenje koje će digitalizirati procese vezane uz prometovanje gradskih autobusa tvrtke Gradski autobusi Varaždin. Prethodno je opisana suština funkcionalnosti koje će uključivati, a to su: praćenje dolazaka i odlazaka na pojedinoj stanici, uživo praćenje lokacije autobusa, online kupovina karata, praćenje voznog reda te organizacija prijevoza.

Treba napomenuti da, iako će rješenje biti neovisno, bit će potrebno interagirati ga s vanjskim sustavima poput GPS sustava radi praćenja lokacije autobusa te API-ima (poput Google API-ja za lakšu registraciju korisnika kao i za omogućavanje beskontaktnog plaćanja pomoću Google Walleta) za eventualnu integraciju s drugim softverskim alatima ili web servisima. 

Osim toga, softver će morati osigurati intuiutivno grafičko sučelja za korisnike, kako bi putnici mogli pristupiti informacijama o voznim linijama i voznom redu, te za zaposlenike tvrtke kako bi mogli administrirati sustav i pratiti operativne podatke. VaraždinBus se također razvija sa pogledom u budućnost te se razmišlja o budućim potrebama za integriracijama  u veći sustav prometa ili informacijski sustav Grada Varaždina. Stoga će se njegovi zahtjevi i sučelja jasno definirati kako bi se osigurala kompatibilnost i interoperabilnost s drugim sustavima.

### 2.1. Funkcije proizvoda

VaraždinBus platforma je zamišljena i razvijena imajući na umu nekoliko tipova korisnika. Osnovna podjela je na putnike te na osoblje gradskog prijevoznog poduzeća (vozači autobusa te administrativno osoblje). S time na umu glavne funkcije proizvoda su:

1. Praćenje lokacije autobusa u realnom vremenu - svaki korisnik moći će uživo pratiti lokaciju određenog autobusa. Stalnim putnicima će to omogućiti da budu informirani o eventualnom kašnjenju te stanju u prometu. Novim putnicima (primjerice turistima) to će omogućiti lakše snalaženje po gradu, dok će osoblju gradskog prijevoznog poduzeća to omogućiti sustavno praćenje te eventualno prilagođavanje ruta i vremena polazaka autobusa.

2. Praćenje voznog reda - korisnici će moći vidjeti točna vremena polazaka autobusa sa svih stanica što će im omogućiti sukladno planiranje vlastitog rasporeda. Ova se funkcinalnost naslanja na prethodno opisanu ali i na neke koje tek slijede.

3. Online kupovinu karata - aplikacije će korisnicima (neovisno o jeziku koji govore) omogućiti da u samo nekoliko klikova sigurno mogu kupiti karte za prijevoz. Uz ovo dolazi i funkcionalnost pohrane karte (primjerice mjesečne) u aplikaciji. No uzevši u obzir različite razine tehničke pismenosti kod putnika, ova platforma ne ukida fizičku kupovinu karata - već planira veliko olakšanje putnicima ali i poduzeću na način da će prema studijama s korisnicima gotovo 80% putnika prijeći na online kupovinu karte. Također valja napomenuti da će se kupovina karte moći obaviti bez potrebe da se kreira korisnički račun, što ima za cilj dodatno smanjenje trenja kod prihvaćanja korisnika ove platforme.

4. Validaciju karte u autobusu - nastavno na prethodnu funkcionalnost, putnici će moći beskontaktno očitati svoju kartu (jednokratnu, dnevnu ili mjesečnu) u autobusu te će se na taj način rasteretiti vozači ali i ubrzati sam proces ukrcaja putnika u autobuse.

5. Provjeru popunjenosti autobusa - nastavno uz praćenje lokacije autobusa, korisnici (putnici ali i administrativno osoblje) će moći vidjeti i popunjenost autobusa. Budući da je Varaždin relativno malen gradić, to će putnicima omogućiti da donesu odluku isplati li im se čekati na autobus ili ne. Ova će funkcionalnost posebice doći do izražaja u najopterećeijim periodima poput Špancirfesta ili Adventa kada je sustav gradskog prijevoza u najvećem opterećenju.

6. Višejezičnost - nastavno na prethodnu funkcionalnost i motivaciju iza nje, višejezičost će ovu platformu podići na novu razinu. S obzirom na važnost turizma za Varaždinsku županiju ali i rastuću populaciju stranih radnika - ova platforma mora biti laka za korištenje osobama koje ne govore hvatski jezik. Tako da će aplikacija biti puštena u produkciju sa podrškom za hrvatski, njemački i engleski jezik.

### 2.3. Karakteristike korisnika

Kako je već spomenuto, ova platforma je namjenjena nekoliko tipova korisnika. Osnovna podjela je na administratvno osoblje javnog gradskog prijevoza Varaždin (tzv. backoffice) te na putnike.

Što se tiče korisnika sa strane poduzeća, za njih je predviđena i obuka korištenja aplikacije te dokumentacija koja specificira njeno korištenje.

Nadalje, vezano za putnike te kako je prethodno opisano, pri razvoju ove platforme mislilo se o različitim razinama pismenosti, različitim govornim jezicima ali i različitim navikama korištenja. Sukladno tome neki od arhetipova putnika su redovni putnik, turist te povremeni putnik. Svaka od tih kategorija zahtjeva neke prilagodbe koje su djelomično već i opisane.

### 2.4. Ograničenja

Neka od ograničenja koja valja imati na umu pri razvoju ove platforme:

1. Zakonska - s obzirom da će postojati registrirani korisnici te da će platforma koristiti i njihove podatke o plaćanju, nužno je osigurati usklađeost sa važećim državnim ali i europskim regulativama. Primarno se ovdje referencira na GDPR.

2. Sklopovska - aplikacija se mora razvijati imajući na umu ograničenja tehnologija koje koristi (primjerice NFC) te mora pružiti i alternativu u slučaju da dođe do greške ili kvara u sustavu. S time na umu putnici će i dalje moći kupiti kartu kod vozača, no to će biti opcija koju se neće niti najmanje poticati. Već će se nagrađivati online kupovina.

3. Financijska ograničenja - projekt razvoja ove platforme ima ograničen te prethodno ugovoren budžet. Takožer, troškovi održavanja moraju biti u prethodno dogovorenim okvirima.


4. Tehnička pismenost korisnika - kao što je prethodno opisano, nemoguće je očekivati stopostotnu prihvaćenost kod čitavog ciljanog segmenta korisnika. Stoga se moraju provoditi i mjere koje će osigurati inkluzivitet ka svim korisnicima, neovisno o njihovom stupnju tehničke pismenosti.

### 2.5. Pretpostavke i ovisnosti

Osnovna je pretpostavka dinamičnost sustava. To se najviše očituje u potrebi za promjenama voznog reda uslijed različite potražnje za prijevozom (primjerice preko ljeta kada je ona osjetno slabija). Nadalje, kako je već opisano - ova platforma se gradi sa ciljem budućih integracija sa različitim drugim gradskim ali i županijskim sustavima.

Posljednje, valja napomenuti i ovisnost o ispravnoj integraciji sa vanjskim API-jevima kao što su Google, GPS te potencijalno i API koji će putnicima u aplikaciji reći i očekivanu vremensku prognozu za njihovo planirano vrijeme polaska kako bi im olakšali planiranje.

### 2.6. Ostalo

Glavna karakteristika visoke kvalitete ove platforme mora biti fleksibilnost i prilagodljivost. Brza i jednstavna prilagodljivost promjenama u potražnji, ali i prilagodljivost zakonskim regulativama. Također je važna razina pristupačnosti (eng. accessibility) koja je zapravio dio regulativne domene s obzirom da su državne službe (ali i progresivno proizvodi privatnih poduzeća koji su namjenjeni javnoj uporabi) obavezni biti digitalno pristupačni korisnicima raznih pozadina. To uključuje, ali nike ograničeno na: slijepe i slabovidne, korisnike sa daltonizmom, korisnike sa epilepsijom te disleksijom. Napominjemo da digitalni proizvodi koju nisu uskladu sa regulativama digitalne pristupačnosti mogu biti izvor pravnih i financijskih sankcija.

## 3. Funkcionalni zahtjevi

### 3.1. Funkcionalni zahtjevi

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

### 3.2. Dinamika realizacije zahtjeva

U inicijalnoj će verziji biti uključene funkcionalnosti pokrivene sljedećim zahtjevima:

1. FZ-01: Aplikacija će svakom tipu korisnika omogućiti pristup čitavom voznom redu.
2. FZ-02: Aplikacija će korisnicima (putnicima) omogućiti kupovinu karata.
3. FZ-03: Aplikacija će putnicima omogućiti beskontaktnu ovjeru karte u autobusu.
4. FZ-06: Aplikacija će korisnicima omogućiti prijavu.
5. FZ-07: Aplikacije će korisniku putniku omogućiti izračun trajanja putovanja za uneseno mjesto polaska i dolaska.

Dok će u idućoj verziji biti pokriveni ostali funkcionalni zahtjevi.


## 4. Nefunkcionalni zahtjevi

### 4.1. Izgled softvera

* NFZ-01: Aplikacija mora pratiti vizualni identitet javnog gradskog poduzeća Varaždinski Buseki.
* NFZ-02: Aplikacija mora sadržavati intuitivno grafičko sučelje koje će osigurati ugodno korisničko iskustvo.
* NFZ-03: Aplikacija se svojim grafičkim sučeljem i vizualnim identitetom mora uklapati u vizualni identitet ostalih digitalnih proizvoda pod okriljem Varaždinske županije.

### 4.2. Upotrebljivost softvera
* NFZ-04: Aplikacija svojim grafičkim sučeljem mora osigurati najvišu razinu (AAA) digitalne pristupačnosti za slijepe, slabovidne te korisnike sa daltonizmom.
* NFZ-05: Grafičko sučelje aplikacije mora biti prlagođeno za korisnike koji boluju od epilepsije te ne smije (koliko je razumno moguće) izazivati epileptičke napadaje.
* NFZ-06: Aplikacija mora sadržavati intuitivnu navigaciju koja će korisnike u svakom trenutku informirati gdje u aplikaciji se nalaze, te gdje je potrebno omogućiti vraćanje na prethodnu stavku navigacije.
* NFZ-07: Aplikacija mora osigurati korištenje putnicima bez nužnosti registracije za sve funkcionalnosti za koje je to moguće, a posebice za kupovinu karata i praćenje voznoga reda.


### 4.3. Performanse
* NFZ-08: Aplikacija mora osigurati minimalnu dostupnost 99.5% vremena u periodu od jedne (1) kalendarske godine.
* NFZ-09: Aplikacija mora osigurati industrijski standard od maksimalno dvije (2) sekunde za vremena čekanja gdje god je to moguće.


### 4.4. Izvođenje i okruženje
* NFZ-11: Aplikacija mora podržavati izvođenje na IOS, Android, MACOS te Windows računalima te mobilnim uređajima.

### 4.5. Sigurnost i privatnost
* NFZ-12: Aplikacija će sukladno sa GDPR odredbama čuvati i kriptirati podatke o korisnicima.

### 4.6. Ostalo
Nema ostalih nefunkcionalnih zahtjeva.

## 5. Skice

U nastavku su priložene skice za neke od osnovnih funkcionalnosti pokrivene nekim od funkcionalnih ali i nefunkcionalnih zahtjeva.

Skica 1. Prijava (FZ-06)

![Slika 1. Provjera popunjenosti autobusa](https://private-user-images.githubusercontent.com/162149457/316298117-ca0c1f9f-189b-426c-980b-2f1c7f995ef5.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTEyNzI3NDIsIm5iZiI6MTcxMTI3MjQ0MiwicGF0aCI6Ii8xNjIxNDk0NTcvMzE2Mjk4MTE3LWNhMGMxZjlmLTE4OWItNDI2Yy05ODBiLTJmMWM3Zjk5NWVmNS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMzI0JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDMyNFQwOTI3MjJaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03MmU3NTMxMjJjNzc5MWNjZGM1OTFiMzkzNWNhODhhNDQwMjc4MWUzMDFhZTI1MjlhZTI5ODk4NGZhODNiZjJlJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.8LxAN9Go_NPdtriM94MRMLUFbyKLa2Bf5Ult1KX03jg)

Skica 2. Provjera popunjenosti autobusa (FZ-04)

![Slika 1. Provjera popunjenosti autobusa](https://private-user-images.githubusercontent.com/162149457/316298001-238c083b-9e32-487f-bcce-d20797664338.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTEyNzI1NTEsIm5iZiI6MTcxMTI3MjI1MSwicGF0aCI6Ii8xNjIxNDk0NTcvMzE2Mjk4MDAxLTIzOGMwODNiLTllMzItNDg3Zi1iY2NlLWQyMDc5NzY2NDMzOC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMzI0JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDMyNFQwOTI0MTFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jY2QwMjExYTNmNzU5MTJiMDAzMzFjYTI1ZGU1MzkyZDUzNmNhZTM0YTk2ZWFiZWNlZWM0MWIyNWY5YTk3ZDkzJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.4gVqAr-1yvXTO73RpRZdTEqlBa2TkFauJrEubmlji5w)

Skica 3. Provjera popunjenosti autobusa (FZ-04)

![Slika 1. Provjera popunjenosti autobusa](https://private-user-images.githubusercontent.com/162149457/316298160-69ead52e-5a74-4496-b44a-d78e371c3fe0.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTEyNzI3NzMsIm5iZiI6MTcxMTI3MjQ3MywicGF0aCI6Ii8xNjIxNDk0NTcvMzE2Mjk4MTYwLTY5ZWFkNTJlLTVhNzQtNDQ5Ni1iNDRhLWQ3OGUzNzFjM2ZlMC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMzI0JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDMyNFQwOTI3NTNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03YWVmNjVhM2VlMmMxMTliZTZmMjNmZjllYzFhYWRjNTU3YzMyNzg5Nzk3MzcwNzQ2N2UwNGZhZDFlNjcyMTkzJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.jkHVpJv5rnjImeuiHESoN-JzWLfvAq0jdwpjKfOErgU)

Skica 4. Provjera popunjenosti autobusa (FZ-04)

![Slika 1. Provjera popunjenosti autobusa](https://private-user-images.githubusercontent.com/162149457/316298187-b603da32-3901-436e-8371-83116ff5c2a0.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTEyNzI4MTQsIm5iZiI6MTcxMTI3MjUxNCwicGF0aCI6Ii8xNjIxNDk0NTcvMzE2Mjk4MTg3LWI2MDNkYTMyLTM5MDEtNDM2ZS04MzcxLTgzMTE2ZmY1YzJhMC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMzI0JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDMyNFQwOTI4MzRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0zZTZmNzkyNjE1NzViYzc4YjAzNTJkNWIzZDc3OGEwMjJmOGMwMzI4ZmJiZDYzYmRjZjViYTc0MWMzYzQ2ZWM4JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.xNwIbZdUjlbwLALDqfxfih2z1xO-5e99bL0Xyq7lxkQ)

Skica 5. Provjera popunjenosti autobusa (FZ-04)

![Slika 1. Provjera popunjenosti autobusa](https://private-user-images.githubusercontent.com/162149457/316298198-7bc37cad-083d-4f77-86a0-e73228682525.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTEyNzI4MzUsIm5iZiI6MTcxMTI3MjUzNSwicGF0aCI6Ii8xNjIxNDk0NTcvMzE2Mjk4MTk4LTdiYzM3Y2FkLTA4M2QtNGY3Ny04NmEwLWU3MzIyODY4MjUyNS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMzI0JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDMyNFQwOTI4NTVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jNjZmZjc4OTQ0MzgwYjk4NjRkYTU1YzdlZTY4ZjkxODNlZTBmMzc1NTJhZjRkOTRlOTk4NDE4MTVlNWFjZjlhJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.yoUIHITKS2Gape1fqA-n8cFgl1Hich4wy9ZqkhoEy0A)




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

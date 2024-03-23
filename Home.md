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

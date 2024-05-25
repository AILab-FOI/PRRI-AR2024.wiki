# CTRL+ESCAPE: BACK TO THE START
- Datum: 22/5/2024
- Inačica: v1.2
- Članovi tima: Paula Narančić, Tea Radić, Maks Patafta, Karlo Jagar, Luka Balažinec, Leo Ćavar, Adam Vojak, Ivan Juras, Marko Kir, Miroslav Nemeth, Petar Filjak, Dominik Černjević, Fran Martinović



## <br> 1. SAŽETAK
### 1.1. KONCEPT IGRE
### 1.2. JEDINSTVENOST
### 1.3. CILJNA PUBLIKA



## <br> 2. IGRANJE (Luka Balažinec)
Ovaj dio dokumenta će se baviti svim funkcionalnostima povezanim sa igranjem unutar naše mobilne videoigre. Korisnici će se pridružiti i upravljati videoigrom preko svojeg mobilnog uređaja njezinim otvaranjem na internetskom pregledniku. Naša AR videoigra, tematski zasnovana na konceptu Escape Room-a donosi jedinstveno i uzbudljivo iskustvo za njezine igrače. Kombinacijom stvarnog okruženja i različitih virtualnih elemenata, igrači će biti suočeni sa brojem izazova i zagonetki. Ova kombinacija omogućuje igračima da dožive osjećaj fizičkog prisustva u digitalnom svijetu, što dodatno pojačava uvučenost u igru i zabavu. <br>

Kroz interaktivnost korisnika, igrači će imati aktivnu ulogu u rješavanju zagonetki i izazova, potičući ih na sudjelovanje i angažman. Osim što će moći fizički manipulirati virtualnim objektima, korisnici će pomoću digitalnih objekata otključavati skrivene tragove ili otkrivati nove informacije. Ova interaktivnost dodatno povećava užitak i angažman igrača. Naglašavajući timski rad, istaknut ćemo mogućnost suradnje među igračima kako bi riješili složenije zagonetke, dodajući elemente socijalnog iskustva. Dinamična priroda igre osigurat će da se prilagodi ponašanju igrača i njihovom napretku, pružajući personalizirano iskustvo i uvijek izazovne situacije. Ovo osigurava da igra uvijek ostaje intrigantna i prilagođena individualnim potrebama svakog igrača. <br>

Osim toga, bit će detaljno opisane osnovne mehanike igre koje će sadržavati opise ključnih mehanizama koji definiraju igranje. To će omogućiti igračima da bolje razumiju kako funkcionira igra i kako mogu maksimalno iskoristiti svoje vještine i sposobnosti. Ove mehanike, ovdje će se opisati načini interakcije s virtualnim objektima te rješavanje zagonetki. Detaljno opisivanje ovih mehanika omogućit će igračima da steknu potrebno razumijevanje za uspješno igranje te da se brže prilagode dinamici igre. Nadalje, prikazat će se progresija unutar igre gdje će se opisati kako igrači napreduju pomoću nivoa i priče. Ovaj aspekt pružit će igračima dublji uvid u razvoj radnje i omogućiti im da se još više užive u svijet igre. <br>

Nakon toga, detaljno će se navesti sve vrste izazova i nagrada koje će se nalaziti unutar videoigre. Izazovi će biti raznovrsni, uključujući logičke zagonetke, fizičke izazove, traženje skrivenih predmeta te suradnju s drugim igračima. Nagrade unutar videoigre će biti znamenke finalne šifre za izlazak iz zaključane sobe unutar koje se oni nalaze. Detaljan pregled izazova i nagrada pomoći će igračima da stvore strategiju za uspješno savladavanje igre te ih motivirati da istraže sve mogućnosti koje igra nudi. Na kraju će biti vizualno prikazano i opisano sučelje naše videoigre i njezino korisničko iskustvo pomoću pregleda sheme upravljanja. Ovo će omogućiti igračima brzo razumijevanje sučelja i intuitivno upravljanje kroz igru.

### 2.1. OSNOVNE MEHANIKE
Cijeli projekt izrade AR videoigre se temelji na open-source biblioteci AR.js koja omogućuje jednostavnu integraciju AR funkcionalnosti u web aplikacije. Ova biblioteka koristi tehnologiju web preglednika i podržava širok spektar uređaja, uključujući mobilne telefone i računalne sustave. Jedna od ključnih značajki AR.js biblioteke je njezina jednostavnost korištenja, gdje se AR iskustava mogu kreirati koristeći samo HTML, CSS i JavaScript, bez potrebe za preuzimanjem dodatnih alata. AR.js podržava različite vrste sadržaja poput 3D modela, videozapisa, slika i teksta. Ova biblioteka također pruža podršku za praćenje pozicije i orijentacije uređaja koristeći senzore poput akcelerometra i žiroskopa. To korisnicima omogućuje da se kreću i istražuju AR prostor oko sebe. <br>

Kako bi korisnici uopće mogli igrati videoigru kao preduvjet im je potreban mobilni uređaj, stabilna internetska veza i ispravna kamera. Kada se videoigra pokrene na internetskoj stranici ona će korisnika pitati za dopuštenje korištenja kamere. Kada on to potvrdi sučelje videoigre će se učitati sa ekranom koji snima scenu stražnje kamere na mobitelu igrača. Kako bi igrač komunicirao s našom videoigrom potrebni su nam markeri i uzorci. Oni omogućuju prepoznavanje i praćenje slika u stvarnom svijetu kako bi se postigla interaktivna proširena stvarnost. Markeri predstavljaju posebno dizajnirane obrasce koji se postavljaju u stvarnom okruženju u obliku isprintane slike na papiru i služe kao referentne točke za AR aplikaciju. Oni se stvaraju korištenjem različitih alata za dizajniranje markera koji se zatim spremaju u odabrani slikovni format poput PNG, JPEG i GIF. Svaki marker mora u paru imati i svoju datoteku uzorka. Ona se implementira u direktorij videoigre i koristi se za povezivanje i prepoznavanje markera kada se skeniraju pomoću kamere. Mi smo za svrhe našeg projekta koristili online alat AR.js Marker Training. Kada se markeri postave u stvarno okruženje, aplikacija može dinamički prikazati digitalni sadržaj na ekranu koji je povezan s tim markerima, poput 3D modela, animacija i teksta. Prednosti korištenja markera su pouzdanost, brzina, preciznost i stabilnost prepoznavanja čak i u lošim uvjetima osvjetljenja i pozadina. <br>

Kako bi se igračima stvorio vizualni element nakon skeniranja markera potrebni su nam 3D modeli koji omogućuju prikazivanje digitalnog svijeta unutar stvarnog okruženja korisnika. Ovi modeli često predstavljaju objekte, likove ili scene koje se dinamički prikazuju na ekranu korisnikovog uređaja kada se koristi AR aplikacija. Za kreiranje i dorađivanje modela za svrhe našeg projekta koristili smo Blender. On je besplatan, open-source alat za 3D modeliranje, animaciju i renderiranje koji nudi razne mogućnosti za izradu detaljnih 3D modela. Kada se modeli stvore u Blenderu, mogu se jednostavno integrirati u projektni direktorij u formatu glTF. Ovi modeli se skeniranjem dinamički prikazuju na korisnikovom ekranu, stvarajući uzbudljiva i interaktivna AR iskustva. Pošto je tematika našeg projekta temeljena na retro futurizmu, modeli su bili odabrani i izrađeni s ciljem da prate konzistentnost igre. Modeli koji će se nalaziti unutar igre su slušalice, radio, kalkulator, laptop, skener, disketa igre, papiri, TV, računalo, terminal, telefon, zidni ekran i tipkovnica. 

### 2.2. PROGRESIJA
U AR Escape Room videoigri naziva "Ctrl+Escape: Back to the Start", igrači će biti uvučeni u napetu digitalnu avanturu gdje će se suočiti s intrigantnim zagonetkama koje će biti srž cjelokupnog iskustva. Videoigra će biti smještena u kompleksu Fakulteta organizacije i informatike (FOI). Priča započinje u sobi budućnosti, gdje igrači otkrivaju da su zarobljeni u virtualnom svijetu stvorenim genijalnom, ali ludom umjetnom inteligencijom. Ona je kroz upravljanje sigurnosnim sustavom odlučila preuzeti kontrolu i zatvoriti sve prisutne unutar jedne sobe. Grupa stručnjaka mora surađivati kako bi deaktivirala AI i oslobodila se iz sobe. Oni to moraju učiniti prije isteka vremena, nakon čega će AI preuzeti potpunu kontrolu. Njihov jedini izlaz je rješavanje tajne zagonetke koja će ih vratiti u stvarni svijet. Cilj igre je pronaći ključ koji će osloboditi igrače iz sobe u koju ih je zaključao AI. Igrači moraju surađivati i koristiti svoje jedinstvene vještine kako bi riješili zagonetke, pronašli tragove i deaktivirali AI sustav. Dok istražuju prostoriju, igrači će primijetiti različite predmete i uređaje koji bi mogli biti ključni za njihov bijeg. Možda će naići na zaključana vrata koja čekaju na pravo kombinaciju znamenki ili na kompjuterski terminal koji zahtijeva hakiranje kako bi se pristupilo skrivenim informacijama. Inženjer može biti od pomoći pri rastavljanju i ponovnom sastavljanju uređaja, dok bi programer mogao pronaći ranjivosti u AI kodu. U međuvremenu, kreativni um u timu može primijetiti uzorke i simbole koji su ključni za rješavanje zagonetki. Dok vrijeme istječe, napetost raste, a igrači moraju brzo misliti i djelovati kako bi izbjegli potpunu kontrolu nad sobom od strane ludog AI-a. Njihov opstanak ovisi o njihovoj sposobnosti da surađuju, budu promišljeni i odlučni u suočavanju sa sve izazovnijim preprekama. <br>

Da izađu iz sobe moraju otključati vrata čija šifra se sastoji od 6 znamenaka. Kako bi dobili sve znamenke i izašli van moraju riješiti sve zagonetke koje se nalaze u sobi. U sobi se ukupno nalazi 12 markera koji su raspodijeljeni u 6 parova. Svaki par se sastoji od 2 povezana modela što znači da jedan vodi do drugog. Neke od zagonetka koje se mogu pronaći u sobi su logički i matematički zadaci, šablone za dešifriranje te zadaci koji zahtijevaju suradnju oba igrača. Neke zagonetke mogu biti trag same po sebi gdje se od igrača očekuje da nešto uoči ili zaključi. Markeri će biti postavljeni diljem cijele prostorije i neki će biti sakriveni unutar ili iza fizičkih objekata. Za rješavanje nekih zagonetki igrači će koristiti fizičke objekte koji su već prije postavljeni unutar prostorije. Rješavanjem zagonetke drugog modela u paru dobiva se jedna znamenka za završnu šifru. Kada se jedna zagonetka riješi povezani model će promijeniti izgled tako da igrači znaju da su prikupili određenu znamenku šifre. Parovi modela nisu povezani i igrači sami odabiru redoslijed rješavanja i tok igre. Nakon što prikupe sve znamenke moraju riješiti završnu zagonetku gdje moraju upisati brojeve i pretvoriti ih u završnu kodnu riječ za izlazak.

### 2.3. IZAZOVI I NAGRADE
### 2.4. SUČELJE I KORISNIČKO ISKUSTVO



## <br> 3. PRIČA I OKRUŽJE (Maks Patafta)

### 3.1. NARATIV

Radnja igre "Ctrl+Escape: Back to Start" smještena je u 90-ima, u vrijeme kada je tehnologija počela doživljavati svoj procvat. Dva glavna lika, Inženjer i Programer, zapeli su u prostoriji budućnosti koju je zloglasna umjetna inteligencija (AI) zaključala. Priča počinje kada ova dva stručnjaka dolaze u prostorije stare zgrade Fakulteta organizacije i informatike (FOI), koja je služila kao istraživački laboratorij za razvoj AI tehnologije, kako bi se susreli sa svojim kolegom.

Međutim, po dolasku, nisu našli svog trećeg člana tima. Umjesto toga, našli su se zarobljeni u futurističkoj sobi, tragajući za izlazom i za svojim nestalim kolegom. Njihov treći partner stigao je nekoliko sati prije njih kako bi radio na projektu umjetne inteligencije, no nešto je pošlo po zlu i AI je preuzeo kontrolu nad prostorijama FOI-a. AI je infiltrirao sve predmete u prostoriji i zarobio njihovog kolegu u maloj, zaštićenoj prostoriji čiji sustav zaključavanja zahtijeva lozinku.

Cilj Inženjera i Programera je izaći iz sobe i spasiti svog kolegu prije nego što istekne vrijeme i AI ih doživotno zarobi. Da bi otključali vrata, moraju pronaći šifru koja se sastoji od 6 znamenaka. Te znamenke dobivaju rješavanjem niza zagonetki koje su raspoređene po sobi. Ukupno se nalazi 12 markera, podijeljenih u 6 parova, gdje jedan vodi do drugog.

Prva zagonetka uključuje dešifriranje Morseovog koda. AI je iskoristio lupanje bivših zatvorenika po stolu za stvaranje ritmičke poruke. Programer skenira marker i otkriva model slušalica, shvaćajući da mora poslušati poruku zatvorenika. Uspješno dešifriranje Morseovog koda daje mu smislenu riječ koja je trag do sljedeće zagonetke. U sljedećoj zagonetki, inženjer nalazi model radija. Inženjer uočava da je radio pokvaren te da se na njegovom malom ekranu prikazuje binarni kod. Inženjer dekodiranjem pomoću ASCII tablice pretvara binarni zapis u slova te time dobiva jedan dio završne šifre.

U drugom setu zagonetka, igrači nailaze na model kalkulatora kojega su koristili pri izračunavanju matematičkih jednadžba za razvoj AI-a. Pored kalkulatora se nalazi neobična matematička zagonetka koju prije nisu vidjeli. Pomoću svojih matematičkih znanja igrači trebaju riješiti zagonetku i dobiti neki dio šifre. Zanimljivo je što je pored kalkulatora postavljen laptop na kojem su istraživači razvijali i spremali promjene svojeg projekta. Igrači uočavaju neobičnu datoteku na početnom zaslonu. Ta datoteka je zaključana te ju trebaju otključati upisivanjem šifre. U datoteci se nalazi pozicija do sljedećeg traga završne šifre. 

Igrači također uočavaju model igrače konzole na kojoj su provodili mnogo svojeg slobodnog vremena. Zaluđeni stresom zbog mogućeg doživotnog zatvora, htjeli su pokrenuti igraču konzolu. U igraćoj konzoli zaglavljena je jedna disketa. AI je namjerno zaglavio disketu i napisao poruku čudnim pismom. Igrači trebaju zaključiti da se ta poruka može pročitati gledanjem slova iz drugačijeg kuta. Ako uspješno pročitaju poruku, dobiti će šifru za izbavljivanje diskete iz konzole. Kada igrači izvade disketu van iz konzole primjećuju da je bila zaglavljena jedna igra koju nisu igrali dugo vremena te naslute da ju je AI podmetnuo. Igrači trebaju zaključiti da je ta igra jedna od tragova za završnu šifru. 

Igrači su se sjetili da bi se umjetna inteligencija mogla sakriti u sklopu televizora te su htjeli upaliti isti televizor. Televizor se nikako ne želi upaliti te igrači moraju uz pomoć modela starih papira proučiti dijagrame za spajanje televizora. Ovdje igrači moraju surađivati tako da prvi igrač govori upute koje su napisane na papiru, a drugi igrač govori što vidi i koje žice mora prespojiti. Nakon što prvi igrač drugome dobro pročita sve upute i drugi igrač dobro odreže sve žice, ostat će samo jedna. Ispod slike će pisati da je jedna od znamenka završne šifre jednaka broju slova od boje žice koja je ostala zadnja na sklopu. 

U sklopu prostorije, igrači su radili svoje projekte na dva računala te time odlaze do prvog računala. Na računalu primjećuju neobičan simbol za spajanje žica kojeg je najvjerojatnije AI nacrtao. Gledajući u prvo računalo, igrači vide neobičnu riječ. Pored modela računala nalaze šablonu za dekodiranje riječi, ali zaključuju da ne mogu dekodirati svoju riječ jer je AI prerazmjestio sve predmete u prostoriji prije nego što su igrači došli u nju. Igrači odlaze do drugog računala da provjere tragove. Pronalaze simbol za spajanje žica i neobičnu riječ. Također su pronašli još jednu šablonu koja ne može dekodirati napisanu riječ za drugo računalo te zaključuju da su šablone međusobno zamijenjene s pripadnim računalima. Igrači si međusobno moraju čitati znakove kako bi dekodirali riječi i dobili set slova koji upućuju na jedan dio završne šifre. 

Nadalje, igrači pronalaze mobitel svojeg zarobljenog kolege te na njemu je zapisan niz brojeva. Pokušali su nazvati taj broj, ali je broj nepostojeći. Zaključuju da kombiniranjem slova na tipkovnici mobitela mogu dobiti riječ iz niza slova koja ih vodi do sljedećeg traga. U prostoriji se nalazi ekran koji se odjednom upali. Igrači dolaze do njega i uviđaju na njemu niz emojija koje je AI generirao. Emoji-ji tvore jednu matematičku operaciju koju kada igrači riješe dobivaju zadnju znamenku za završnu šifru. 

Nakon što su igrači napokon sakupili svih 6 znamenaka završne šifre moraju otići do izlaznih vrata. Na vratima se nalazi model terminala za otključavanje vrata. Točnim upisivanjem znamenaka šifre, dobivaju niz krivo raspoređenih slova. Kada dešifriraju niz slova, igrači moraju reći dobivenu riječ te time deaktiviraju kontrolu AI (umjetne inteligencije) i spašavaju sebe i svojeg zatočenog kolegu. 

### 3.2. POSTAVKE SVIJETA
### 3.3. LIKOVI



## <br> 4. VIZUALI (Tea Radić)

### 4.1. VIZUALNI STIL
Igra koristi retro futuristički stil s low-poly modelima. Dizajn je minimalistički, ali bogat detaljima koji podsjećaju na estetiku 80-ih godina s futurističkim elementima. 
Inspiracija dolazi iz retro videoigara i tehnologije 80-ih godina, uključujući stare računalne terminale, CRT televizore, stara računala i slično. Kombinacija ovih elemenata s futurističkim detaljima stvara jedinstvenu atmosferu igre.

### 4.2. OPIS 3D MODELA
**Model slušalica**:<br/>
Over-ear slušalice, crne boje, s jastučićima za uši i trakom za glavu.
* **Zagonetka**: Skeniranjem markera vidi se model slušalica i dešifriranjem Morseovog koda dolazi se do sljedećeg traga.
* **Poveznica na model**: https://opengameart.org/content/headphone-0 

**Model radija**:<br/>
Starinski radio s drvenom i metalnom vanjštinom i ručkom za nošenje. Ima veliki okrugli gumb za podešavanje frekvencije i mali ekran koji prikazuje binarni kod. Dizajn je klasičan, podsjeća na uređaje iz sredine 20. stoljeća.
* **Zagonetka**: Skeniranjem markera vidi se model radija i dešifrira se binarni kod pomoću ASCII tablice.
* **Poveznica na model**: https://opengameart.org/content/radio-0 

**Kalkulator**:<br/>
Stari kalkulator crne boje s velikim tipkama i jednostavnim LED ekranom.
* **Zagonetka**: Skeniranjem markera vidi se model kalkulatora i rješava se matematička zagonetka.
* **Poveznica na model**: https://opengameart.org/content/low-spec-retro-computer-zx-spectrum 

**Laptop**:<br/>
Stariji model prijenosnog računala crne boje s debljim kućištem. Ima mali ekran s debelim okvirom, klasičnu tipkovnicu s većim, razmaknutim tipkama i touchpad s dvije tipke.
* **Zagonetka**: Skeniranjem markera vidi se model laptopa i pronalazi se zaključana datoteka te rješava Sudoku zagonetka.
* **Poveznica na model**: https://opengameart.org/content/laptop-0 

**Igraća konzola**: <br/>

**Disketa**: <br/>
Klasična disketa sive boje s naljepnicom poznate videoigre Grand Theft Auto V. Dizajn je jednostavan i tipičan za računalne diskete iz kasnih 1980-ih i ranih 1990-ih.
* **Zagonetka**: Detaljnim proučavanjem modela diskete zaključuje se koja je riječ povezana s videoigrom i omotom.
* **Poveznica na model**: https://opengameart.org/content/game-cartridge

**Papiri s dijagramima**: <br/>
Stari, požutjeli papiri s dijagramima za spajanje televizora.
* **Zagonetka**: Prate se dijagrami spajanja žica kako bi se riješila zagonetka.
* **Poveznica na model**: https://opengameart.org/content/3d-dungeon-debris-paper

**Stari televizor**: <br/>
CRT televizor s debelim kućištem ugrađen u drveni ormar. Dizajn podsjeća na kućanske aparate iz sredine 20. stoljeća.
* **Zagonetka**: Koriste se upute s papira za spajanje žica na modelu starog televizora.
* **Poveznica na model**: https://opengameart.org/content/low-poly-old-crt-tv 

**Stara računala**: <br/>
Dva modela starih računala tipična za razdoblja iz kasnih 1980-ih i ranih 1990-ih. Monitori su veliki i teški s debelim okvirima.
* **Zagonetka**: Povezuju se dva modela računala i koriste se šablone za dešifriranje kodova.
* **Poveznice na modele**: <br/>
https://opengameart.org/content/old-computer-0<br/>
https://opengameart.org/content/old-terminal

**Mobitel**: <br/>
Model mobitela s dizajna karakterističnog za mobitele iz ranih 2000-ih. Ima mali ekran i tipkovnicu. 
* **Zagonetka**: Dešifrira se niz brojeva pomoću rasporeda tipki na starom mobitelu.
* **Poveznica na model**: https://opengameart.org/content/old-phone

**Ekran s Emojijima**: <br/>
Ekran na kojem su prikazani Emojiji koje igrači moraju dešifrirati.
* **Zagonetka**: Dešifriraju se Emojiji za dobivanje zadnje znamenke šifre.
* **Poveznica na model**: https://opengameart.org/content/victorian-picture-frame

**Terminal za otključavanje vrata**: <br/>
Model ima tipkovnicu za unos šifre, tipičnu za sigurnosne sustave. Pravokutnog je oblika, s 12 velikih, kvadratnih tipki raspoređenih u tri reda po četiri tipke. Tipke su bijele boje, s crnim brojevima i simbolima. Iznad tipkovnice nalaze se dva okrugla indikatora, jedan zeleni i jedan crveni, koji signaliziraju status sustava.
* **Zagonetka**: Skeniranjem markera na vratima koristi se model terminala za otključavanje vrata pomoću kodne riječi.
* **Poveznica na model**: https://www.turbosquid.com/3d-models/cc0-keypad-door-lock-3d-model-2196082

### 4.3. DIZAJN OKRUŽJA
Igra se odvija u dvorani (učionici) na fakultetu. Markeri su postavljeni po cijeloj dvorani, na stolovima, zidovima. Neki modeli su skriveni ispod stolova, stolica te na drugim mjestima.


## <br> 5. ZVUK I GLAZBA (Adam Vojak)

### 5.1. ZVUČNI EFEKTI
### 5.2. GLAZBA



## <br> 6. TEHNIČKI OPIS (Maks Patafta)

### 6.1. STROJ IGRE
### 6.2. PLATFORME
### 6.3. SUSTAVSKI ZAHTJEVI



## <br> 7. PLAN RAZVOJA (Karlo Jagar)

### 7.1. KLJUČNE TOČKE
### 7.2. PREGLED PRORAČUNA
### 7.3. ANALIZA RIZIKA



## <br> 8. MARKETING I MONETIZACIJA (Paula Narančić)

### 8.1. MARKETINŠKA STRATEGIJA
### 8.2. STRATEGIJA MONETIZACIJE



## <br> 9. DODACI

### 9.1. REFERENCE

### 9.2. IZVORI I LICENCE
- "Keypad Door Lock" model (https://www.turbosquid.com/3d-models/cc0-keypad-door-lock-3d-model-2196082)
- "Victorian Picture Frame" model (https://opengameart.org/content/victorian-picture-frame)
- "Low Poly Old CRT TV" model (https://opengameart.org/content/low-poly-old-crt-tv)
- "3D Dungeon Debris Paper" model (https://opengameart.org/content/3d-dungeon-debris-paper)
- "Old Computer" model (https://opengameart.org/content/old-computer-0)
- "Game Cartridge" model (https://opengameart.org/content/game-cartridge)
- "Laptop" model (https://opengameart.org/content/laptop-0)
- "Headphone" model (https://opengameart.org/content/headphone-0)
- "Radio" model (https://opengameart.org/content/radio-0)
- "Low Spec Retro Computer" model (https://opengameart.org/content/low-spec-retro-computer-zx-spectrum)
- "Sci-Fi Hand Scanner" model (https://opengameart.org/content/sci-fi-hand-scanner)
- "Old Terminal" model (https://opengameart.org/content/old-terminal)
- "Inalambric Phone" model (https://opengameart.org/content/inalambric-phone)

### 9.3. RJEČNIK
- glTF - Graphics Library Transmission Format

### 9.4. DNEVNIK PROMJENA
- v1.0 (21.5.2024) - Kreirana struktura dokumenta i dodane licence za sve korištene modele unutar projekta. Napisani tekstovi za dijelove 2. Igranje, 2.1. Osnovne mehanike i 2.2. Progresija te dodani novi pojmovi u rječnik.
- v1.1 (22.5.2024) - Opisani vizuali igre.
- v1.2 (25.5.2024) - Opisan narativ igre.
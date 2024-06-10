# CTRL+ESCAPE: BACK TO THE START
- Inačica: v1.7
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

#### 1. ZAGONETKA
Prvi igrač skeniranjem markera vidi model slušalica i mora dešifrirati Morseov kod kako bi došao do sljedećeg traga. Igrač će ispod tog markera pronaći šablonu za rješavanje Morseovog koda i QR kod koji će, kada je skeniran, igrača usmjeriti na stranicu koja će mu preko zvučnika na mobitelu projicirati Morseov kod. Zvuk Morseovog koda ćemo sami snimiti tako da igraču daje slova koja mora spojiti u riječ koja ga vodi do mjesta sljedećeg markera u paru <br>

Rješenje i sljedeći trag će biti riječ "Radijator" prikazana pomoću Morseovog koda .-. .- -.. .. .--- .- - --- .-.

<p align="center">
  <img src="https://opengameart.org/sites/default/files/styles/medium/public/Headphone__Preview_01_0.png" height="250">
  <img src="https://github.com/AILab-FOI/PRRI-AR2024/assets/126482807/974bb159-e86a-4dc2-b098-aa8111149129" height="250">
</p>

Drugi igrač skeniranjem markera vidi model radija i uočava da je on pokvaren i da se na njegovom malom ekranu prikazuje binarni kod. Ispod markera će se nalaziti binarni kod i ASCII tablica za pretvaranje koda u slova. Igrač najprije pretvara binarni zapis u slova. Kada igrač dobi sva slova mora ih presložiti da dobi smislenu riječ koja se odnosi na jednu znamenku šifre. <br>

Nakon pretvaranja binarnog zapisa 1010110 1000101 1000100 1010100 1000101 u slova dobiva se "VEDTE" što kao rezultat daje znamenku 9.

<p align="center">
  <img src="https://opengameart.org/sites/default/files/styles/medium/public/preview_hires.png" height="250">
  <img src="https://i.pinimg.com/originals/d0/bd/a1/d0bda14eabd91540753f8ac1068812ab.jpg" height="250">
</p> <br>

#### 2. Zagonetka
Prvi igrač skeniranjem markera vidi model kalkulatora i ispod njega na papiru vidi matematičku zagonetku. Matematička zagonetka se sastoji od četiri nepoznanice koje igrač mora zamijeniti s brojevima koristeći matematičke operacije. Kada igrač dobi rješenja za sva slova unutar zagonetke uočit će da se ispod nje nalazi slika te mora zaključiti da se spajanjem svih rješenja dobiva lozinka koja otključava nešto u sobi. <br>

Rješenja matematičke zagonetke su A = 6, B = 10, C = 18 i D = 33 što zajedno daje lozinku 6101833. 

<p align="center">
  <img src="https://opengameart.org/sites/default/files/styles/medium/public/preview_zx_spectrum.png" height="250">
  <img src="https://github.com/AILab-FOI/PRRI-AR2024/assets/126482807/d9074446-37ec-40c4-bd18-6982856fefa3" height="250">
</p>
<p align="center">
  <img src="https://github.com/AILab-FOI/PRRI-AR2024/assets/126482807/5c532c04-737d-40b7-b16e-e9b3b77de70f" height="100">
</p>

Drugi igrač mora doći do laptopa i pronaći zaključanu datoteku te upisati šifru. U datoteci će pisati pozicija sljedećeg traga. Kada igrači dođu do sljedećeg traga i pronađu papir ponovo će skenirati marker na njemu. Ovdje će se opet pojaviti model laptopa i ispod njega će se na papiru nalaziti Sudoku zagonetka. U zagonetki će se na određenoj poziciji nalaziti simbol. Kada igrač ispuni cijelu zagonetku s brojevima onda će morati pročitati broj na toj poziciji koji je zapravo dio završne šifre. <br>

Kada igrač na laptopu otvori datoteku prikazuje se trag "Mašina". Kada dođe do mašine, pronađe i riješi Sudoku kao rezultat dobiva znamenku 3.

<p align="center">
  <img src="https://opengameart.org/sites/default/files/styles/medium/public/laptop3D.png" height="250">
  <img src="https://github.com/AILab-FOI/PRRI-AR2024/assets/126482807/3c04f2e4-cb49-4c90-aa19-8254bf8de595" height="250">
</p> <br>

#### 3. ZAGONETKA
Kada prvi igrač skenira marker prikazuje mu se igrača konzola u kojoj je zaglavljena disketa. Igrač mora pronaći šifru s kojom može izvaditi disketu van. Zagonetka za šifru je napisana čudnim pismom kojeg igrač treba dešifrirati. Igrač ovdje treba zaključiti da pismo može pročitati iz drugačijeg kuta i da tekst treba poslikati pomoću kamere na mobitelu. Kada sliku ponovno otvori i pogleda iz određenog kuta mobitela otkriti će poziciju sljedećeg traga. <br>

Rješenje ovog dijela zagonetke je trag "Ispod stola".

<p align="center">
  <img src="https://opengameart.org/sites/default/files/styles/medium/public/hand_scanner_open.png" height="250">
  <img src="https://github.com/AILab-FOI/PRRI-AR2024/assets/126482807/756fb0b2-d4c9-4600-ac09-7c7825e75258" height="250">
</p> <br>

Drugi igrač dolazi do sljedećeg markera i otkriva lozinku. Kada ju on unese u konzolu, disketa će se izbaciti van. Kada skenira marker koji se nalazi na papiru pokazuje mu se model diskete. Detaljnim proučavanjem diskete uočava da je riječ o poznatoj videoigri. Mora zaključiti da nešto povezano s videoigrom i njezinim omotom daje jednu od znamenki završne šifre. <br>

Na papiru će pisati "Pronašli ste lozinku za otključavanje konzole!". Pošto se na disketi prikazuje slika videoigre Grand Theft Auto 5, igrač treba zaključiti da je rješenje ove zagonetke znamenka 5.

<p align="center">
  <img src="https://github.com/AILab-FOI/PRRI-AR2024/assets/126482807/546089c6-d077-411a-a58e-4e5ee01eb155" height="250">
</p> <br>

#### 4. Zagonetka
Kada prvi igrač skenira marker pojavljuje se model starih papira na kojima su prikazani dijagrami spajanja televizora. Igrači zaključuju da jedan od njih mora ostati kod uputa dok drugi mora doći do fizičkog televizora koji se nalazi na drugom kraju sobe jer se tamo vrlo vjerojatno nalazi drugi marker.

<p align="center">
  <img src="https://opengameart.org/sites/default/files/styles/medium/public/preview_image_001_4.png" height="250">
  <img src="https://github.com/AILab-FOI/PRRI-AR2024/assets/126482807/21044b86-0497-4bef-b27b-34b96c8fbd14" height="250">
</p> <br>

Drugi igrač dolazi do drugog kraja sobe i skenira marker na kojemu se nalazi model starog televizora. Na istom papiru se nalazi slika sa setom spojenih žica. Nakon što prvi igrač drugome dobro pročita sve upute i drugi igrač dobro odreže sve žice ostat će samo jedna. Ispod slike će pisati da je jedna od znamenka završne šifre jednaka broju slova od boje žice koja je ostala zadnja na sklopu. <br>

Na papiru će pisati "Znamenka je jednaka broju slova od boje žice koja je ostala". Žica koja će ostati nakon točnog rješavanja ove zagonetke je bijele boje, što znači da je rješenje znamenka 6.

<p align="center">
  <img src="https://opengameart.org/sites/default/files/styles/medium/public/ekran_goruntusu_63.png" height="250">
  <img src="https://steamuserimages-a.akamaihd.net/ugc/402304910894343195/9C3A06845BB0DFBD6932224C3162E16A4B3316B0/" height="250">
</p> <br>

#### 5. Zagonetka
Prvi igrač skenira marker i pred njim se pojavljuje model starog računala. Isto tako uočava simbol za spajanje žica. Osim simbola, na papiru se još nalazi šablona za dešifriranje koda i riječ koja je napisana u kodu drugačijem od onog koji se nalazi na šabloni. Igrač zaključuje da se negdje drugdje mora nalazi šablona za rješavanje njegovog koda. Drugi igrač šetanjem po sobi uočava da se na još jednome papiru ponavlja isti simbol. Kada on skenira marker na tom papiru pojavljuje se model drugog starog računala i igrači zaključuju da se računala trebaju povezati kako bi se dobilo rješenje. Drugi igrač na svome papiru vidi šablonu za rješavanje koda prvog papira, ali isto tako vidi riječ koju ne može dešifrirati bez pomoći prvog igrača. Igrači si međusobno moraju čitati znakove kako bi dobili set slova. Rješenja zagonetki su dvije riječi od kojih svaka simbolizira jednu brojku. Na dnu papira piše rečenica „Podijeli veći s manjim“. Igrači zaključuju da trebaju podijeliti brojeve i tako dobivaju još jednu znamenku završne šifre. <br>

Nakon što oba igrača prevedu svoje kodove dobiti će brojeve 12 i 4. Kada ih podijele kao rezultat ove zagonetke dobivaju znamenku 3.

<p align="center">
  <img src="https://opengameart.org/sites/default/files/styles/medium/public/old_computer_0.png" height="250">
  <img src="https://github.com/AILab-FOI/PRRI-AR2024/assets/126482807/0a6e1ff9-f6e4-47b2-a603-97eb52a57efb" height="250">
</p> <br>
<p align="center">
  <img src="https://github.com/AILab-FOI/PRRI-AR2024/assets/126482807/46128e76-896d-4f88-ad16-055b3dbfdc27" height="250">
  <img src="https://github.com/AILab-FOI/PRRI-AR2024/assets/126482807/351ac9e4-6eee-4591-a5e5-67351b280d31" height="250">
  <img src="https://github.com/AILab-FOI/PRRI-AR2024/assets/126482807/cd28d785-a6f5-4844-a2aa-6233d2221243" height="250">
</p> <br>

#### 6. Zagonetka
Prvi igrač skenira marker nakon čega mu se pojavljuje model mobitela. Na istom papiru se nalazi niz brojeva koji simboliziraju način unosa slova na starom tipu mobitela na tipke. Igrači se moraju prisjetiti rasporeda tipki na tipkovnici i slova na pojedinoj tipki kako bi dešifrirali ovaj trag. Točnim rješavanjem će dobiti informaciju o tome gdje se nalazi sljedeći dio zagonetke. <br>

Točnim dešifriranjem koda 444 9999 2 6 2 7777 444 66 33 dobiva se trag "Iza mašine".

<p align="center">
  <img src="https://opengameart.org/sites/default/files/styles/medium/public/3_118.png" height="250">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/7/73/Telephone-keypad2.svg/1200px-Telephone-keypad2.svg.png" height="250">
</p> <br>
<p align="center">
  <img src="https://github.com/AILab-FOI/PRRI-AR2024/assets/126482807/344b5897-63fe-4857-b9ac-f4cdbfe411ac" height="150">
</p> <br>

Drugi igrač pronalazi drugi dio zagonetke i skenira marker gdje mu se prikazuje model ekrana na zidu. Na ekranu se nalazi niz Emoji-a. Na papiru ispod markera nalaze se upute za dešifriranje ovog koda. Nakon što se oduzmu brojevi koji se dobe rješavanjem zagonetke dobiva se znamenka koja se treba oduzeti sa brojem 7 kako bi se dobila zadnja znamenka šifre. <br>

Ako se Emoji-i dešifriraju dobiva se 79 - 64 što daje 15 kao rezultat. Na papiru piše "Oduzmi rješenje sa sretnim brojem". Kada se 15 oduzme sa 7 kao rezultat se dobiva znamenka 8.

<p align="center">
  <img src="https://github.com/AILab-FOI/PRRI-AR2024/assets/126482807/9984ff58-bf43-4d05-886f-c8ed7ddb21be" height="250">
  <img src="https://github.com/AILab-FOI/PRRI-AR2024/assets/126482807/161c45ee-728b-4ae3-ac91-cfd734a06fc6" height="250">
</p> <br>

#### Završna zagonetka
Kako bi igrači izašli iz sobe moraju skenirati marker koji se nalazi na vratima. Kada skeniraju marker pojavljuje se model terminala za otključavanje vrata. Na papiru na kojemu se nalazi marker također se nalaze i upute za dešifriranje brojeva. Kada skupe sve znamenke koje su otkrili i dešifriraju ih dobivaju niz krivo raspoređenih slova. Oni zatim ta slova moraju posložiti tako da ona daju jednu smislenu riječ. Kada točnu riječ upišu u mobitel dobit će obavijest da su se vrata otključala i mogu slobodno izaći iz prostorije. Dobivanjem kodne riječi završava igra „Ctrl+Escape: Back to the Start“. <br>

Kada se znamenke 935638 pretvore u slova dobiva se "ONRENU". Kada se slova preslože dobiva se smislena riječ "NEURON" koja predstavlja ključ za izlazak iz zaključane sobe.

<p align="center">
  <img src="https://github.com/AILab-FOI/PRRI-AR2024/assets/126482807/ea8bc24c-6302-404b-93d0-3f6225453ebc" height="250">
  <img src="https://github.com/AILab-FOI/PRRI-AR2024/assets/126482807/59cbe3be-29d9-4ac0-90ba-32371d39672a" height="250">
</p> <br>

### 2.4. SUČELJE I KORISNIČKO ISKUSTVO
Kada se aplikacija pokrene, igrače dočekuje početna stranica s imenom igre "Ctrl + Escape: Back to the Start" i kratkim opisom scenarija igre. Ova retro hakerska igra, stilizirana u crnoj i zelenoj boji, vodi igrače kroz uzbudljivi svijet kodiranja i dešifriranja, u kojem moraju surađivati kako bi pobjegli iz virtualne sobe za bijeg.

Nakon uvodnog scenarija, sljedeći dio stranice detaljno opisuje pravila igre. Dva igrača se moraju uključiti u "lobby" igre. Prvi igrač koji se pridruži postaje administrator i ima mogućnost pokretanja igre. Cilj igre je skenirati markere na papiru pomoću kamere mobilnog uređaja kako bi se otkrili 3D modeli predmeta. Nakon svakog skeniranja, prikazuje se dodatni opis modela i popratni zadaci koje igrači moraju riješiti. Konačni cilj je skenirati marker na vratima kako bi se otvorila posebna stranica za unos zadnje šifre koja omogućava izlazak iz escape rooma. Nakon što administrator pokrene igru, otvara se nova stranica s prikazom stražnje kamere igračeva mobitela. Ova stranica je također dizajnirana u retro hackerskom stilu s dominantnim crnim i zelenim bojama, kako bi se zadržao konzistentan vizualni dojam kroz cijelo korisničko sučelje.

Kada igrači skeniraju markere na papiru, na njihovim mobitelima se pojavljuju 3D modeli predmeta. Svaki model dolazi s dodatnim opisom i popratnim zadacima koje igrači moraju riješiti kako bi napredovali u igri. Ovi zadaci su ključni za napredovanje i otkrivanje šifre potrebne za završetak igre. Nakon što igrači riješe sve zadatke, moraju skenirati marker na vratima. Ovaj marker otvara posebnu stranicu za unos zadnje šifre. Nakon što ispravno unesu šifru, igrači uspješno izlaze iz escape rooma, završavajući igru.



## <br> 3. PRIČA I OKRUŽJE (Maks Patafta)

### 3.1. NARATIV

Radnja igre "Ctrl+Escape: Back to Start" smještena je u 90-ima, u vrijeme kada je tehnologija počela doživljavati svoj procvat. Dva glavna lika, Inženjer i Programer, zapeli su u prostoriji budućnosti koju je zloglasna umjetna inteligencija (AI) zaključala. Priča počinje kada ova dva stručnjaka dolaze u prostorije stare zgrade Fakulteta organizacije i informatike (FOI), koja je služila kao istraživački laboratorij za razvoj AI tehnologije, kako bi se susreli sa svojim kolegom.

Međutim, po dolasku, nisu našli svojeg mentora koji je radio na projektu oživljavanja umjetne inteligencije pod imenom „F.U.I.“. Umjesto toga, našli su se zarobljeni u futurističkoj sobi, tragajući za izlazom i za svojim nestalim mentorom. Njihov mentor stigao je nekoliko sati prije njih kako bi radio na projektu umjetne inteligencije, no nešto je pošlo po zlu i AI je preuzeo kontrolu nad prostorijama FOI-a. AI je infiltrirao sve predmete u prostoriji i zarobio njihovog mentora u maloj, zaštićenoj prostoriji, čiji sustav zaključavanja zahtijeva lozinku. Mentor je računao na to da će stvari krenut po zlu te je tako još prije nezgodnog događaja izradio „Plan B“ za moguću destrukciju projekta tako da je ostavljao tragove za izbavljenje iz prostorije. Tragovi koje je ostavljao su obliku zagonetaka koje bi njegovi studenti trebali znati riješiti. 

Cilj Inženjera i Programera je izaći iz sobe i spasiti svog kolegu prije nego što istekne vrijeme i AI ih doživotno zarobi. Mentor je predvidio loše situacije, ali nije računao na to da će umjetna inteligencija zagospodariti svim tehnološkim uređajima u prostoriji te tako namjestiti tajmere na računalima koji će izazvati eksploziju. Inženjer i Programer moraju pronaći šifru koja otključava vrata i deaktivira eksploziju zgrade. Da bi otključali vrata, moraju pronaći šifru koja se sastoji od 6 znamenaka. Te znamenke dobivaju rješavanjem niza zagonetki koje su raspoređene po sobi. Ukupno se nalazi 12 markera, podijeljenih u 6 parova, gdje jedan vodi do drugog.

Prva zagonetka uključuje dešifriranje Morseovog koda. AI je iskoristio lupanje bivših zatvorenika po stolu za stvaranje ritmičke poruke. Programer skenira marker i otkriva model slušalica, shvaćajući da mora poslušati poruku zatvorenika. Uspješno dešifriranje Morseovog koda daje mu smislenu riječ koja je trag do sljedeće zagonetke. U sljedećoj zagonetki, inženjer nalazi model radija. Inženjer uočava da je radio pokvaren te da se na njegovom malom ekranu prikazuje binarni kod. Inženjer dekodiranjem pomoću ASCII tablice pretvara binarni zapis u slova te time dobiva jedan dio završne šifre.

U drugom setu zagonetka, igrači nailaze na model kalkulatora kojega su koristili pri izračunavanju matematičkih jednadžba za razvoj AI-a. Pored kalkulatora se nalazi neobična matematička zagonetka koju prije nisu vidjeli. Pomoću svojih matematičkih znanja igrači trebaju riješiti zagonetku i dobiti neki dio šifre. Zanimljivo je što je pored kalkulatora postavljen laptop na kojem su istraživači razvijali i spremali promjene svojeg projekta. Igrači uočavaju neobičnu datoteku na početnom zaslonu. Ta datoteka je zaključana te ju trebaju otključati upisivanjem šifre. U datoteci se nalazi pozicija do sljedećeg traga završne šifre.

Igrači također uočavaju model igrače konzole na kojoj su provodili mnogo svojeg slobodnog vremena. Zaluđeni stresom zbog mogućeg doživotnog zatvora, htjeli su pokrenuti igraču konzolu. U igraćoj konzoli zaglavljena je jedna disketa. AI je namjerno zaglavio disketu i napisao poruku čudnim pismom. Igrači trebaju zaključiti da se ta poruka može pročitati gledanjem slova iz drugačijeg kuta. Ako uspješno pročitaju poruku, dobiti će šifru za izbavljivanje diskete iz konzole. Kada igrači izvade disketu van iz konzole primjećuju da je bila zaglavljena jedna igra koju nisu igrali dugo vremena te naslute da ju je AI podmetnuo. Igrači trebaju zaključiti da je ta igra jedna od tragova za završnu šifru.

Igrači su se sjetili da bi se umjetna inteligencija mogla sakriti u sklopu televizora te su htjeli upaliti isti televizor. Televizor se nikako ne želi upaliti te igrači moraju uz pomoć modela starih papira proučiti dijagrame za spajanje televizora. Ovdje igrači moraju surađivati tako da prvi igrač govori upute koje su napisane na papiru, a drugi igrač govori što vidi i koje žice mora prespojiti. Nakon što prvi igrač drugome dobro pročita sve upute i drugi igrač dobro odreže sve žice, ostat će samo jedna. Ispod slike će pisati da je jedna od znamenka završne šifre jednaka broju slova od boje žice koja je ostala zadnja na sklopu.

U sklopu prostorije, igrači su radili svoje projekte na dva računala te time odlaze do prvog računala. Na računalu primjećuju neobičan simbol za spajanje žica kojeg je najvjerojatnije AI nacrtao. Gledajući u prvo računalo, igrači vide neobičnu riječ. Pored modela računala nalaze šablonu za dekodiranje riječi, ali zaključuju da ne mogu dekodirati svoju riječ jer je AI prerazmjestio sve predmete u prostoriji prije nego što su igrači došli u nju. Igrači odlaze do drugog računala da provjere tragove. Pronalaze simbol za spajanje žica i neobičnu riječ. Također su pronašli još jednu šablonu koja ne može dekodirati napisanu riječ za drugo računalo te zaključuju da su šablone međusobno zamijenjene s pripadnim računalima. Igrači si međusobno moraju čitati znakove kako bi dekodirali riječi i dobili set slova koji upućuju na jedan dio završne šifre.

Nadalje, igrači pronalaze mobitel svojeg zarobljenog kolege te na njemu je zapisan niz brojeva. Pokušali su nazvati taj broj, ali je broj nepostojeći. Zaključuju da kombiniranjem slova na tipkovnici mobitela mogu dobiti riječ iz niza slova koja ih vodi do sljedećeg traga. U prostoriji se nalazi ekran koji se odjednom upali. Igrači dolaze do njega i uviđaju na njemu niz emojija koje je AI generirao. Emoji-ji tvore jednu matematičku operaciju koju kada igrači riješe dobivaju zadnju znamenku za završnu šifru.

Nakon što su igrači napokon sakupili svih 6 znamenaka završne šifre moraju otići do izlaznih vrata. Na vratima se nalazi model terminala za otključavanje vrata. Točnim upisivanjem znamenaka šifre, dobivaju niz krivo raspoređenih slova. Kada dešifriraju niz slova, igrači moraju reći dobivenu riječ te time deaktiviraju kontrolu AI (umjetne inteligencije) i spašavaju sebe i svojeg zatočenog mentora.


### 3.2. POSTAVKE SVIJETA

Svijet igre "Ctrl+Escape: Back to Start" smješten je u stvarnom prostoru zgrade 2 Fakulteta organizacije i informatike (FOI), točnije u holu te zgrade. Ovaj hol je prostran i ispunjen raznim kutovima i objektima, savršen za skrivanje markera koji čine srž zagonetki unutar igre. Markeri su skriveni ispod hrpa knjiga, pričvršćeni na zidove, skriveni ispod stolova, iza televizora, i čak iza aparata za pića. Stol za stolni tenis, često korišten za odmor i opuštanje, sada postaje mjesto gdje se može pronaći ključni trag za bijeg. Svaki kutak hola krije potencijalno rješenje ili alat koji igrači moraju iskoristiti kako bi napredovali u igri.

Fiktivna radnja priče smještena je u uzbudljive 90-te godine, doba kada je tehnologija počela značajno napredovati i transformirati svakodnevni život. Ovaj period donosi sa sobom nostalgični osjećaj, s klasičnim računalima, starim televizorima, igraćim konzolama i radijima koji ispunjavaju prostor. Svi ovi uređaji postavljeni su u prostoriji koja je služila kao istraživački laboratorij za razvoj AI tehnologije. Laboratorij je mjesto gdje su studenti i znanstvenici istraživači radili zajedno na stvaranju naprednih informatičkih sustava i još nepoznatih oblika umjetne inteligencije.

Prostorija budućnosti, kako je nazivaju, opremljena je najnovijom tehnologijom tog doba. Računala su središnji dio laboratorija, često korištena za programiranje i simulacije. Televizori, koji su nekad služili za prikazivanje edukativnih materijala i demonstracija, sada su pokvareni i predstavljaju ključni element zagonetke koje igrači moraju riješiti. Igraće konzole, koje su bile izvor zabave i relaksacije za istraživače, sada skrivaju tragove i zagonetke koje vode ka rješenju misterije. Terminal za otključavanje vrata, sofisticiran i futuristički, predstavlja posljednju prepreku koju igrači moraju savladati kako bi pobjegli. Prostor također sadrži elemente iz stvarnog života koji su prilagođeni potrebama igre. Aparati za pića i stolovi za stolni tenis pružaju dodatne lokacije za skrivanje markera, dok stare knjige i dijagrami koji su rasuti po laboratoriju pomažu igračima da dekodiraju zagonetke.

### 3.3. LIKOVI

U igri "Ctrl+Escape: Back to Start" glavni likovi su Inženjer i Programer. Zloglasna umjetna inteligencija AI nema ulogu igraćeg lika u igri, već predstavlja sustav koji upravlja igrom. Svaki od njih ima specifične uloge koje pridonose napretku radnje i rješavanju zagonetki unutar igre.

**Inženjer** je stručnjak za mehaničke i elektroničke sustave, s razumijevanjem hardverskih komponenti i njihovog funkcioniranja. Njegova uloga u igri je ključna, jer se suočava s brojnim zadacima koji zahtijevaju tehničku ekspertizu. Inženjer je odgovoran za rastavljanje i ponovno sastavljanje uređaja, dešifriranje fizičkih dijagrama i prespajanje žica prema specifičnim uputama. Njegove vještine su neophodne za rješavanje zagonetki koje uključuju popravke i manipulaciju tehničkih uređaja, kao što su radiji, televizori i drugi elektronički aparati. Njegova sposobnost da dekodira binarne zapise i koristi ASCII tablice za pretvaranje binarnih kodova u smislene informacije pomaže timu da napreduje kroz igru.

**Programer** je majstor kodiranja i računalne sigurnosti. Njegova uloga u igri uključuje pronalaženje ranjivosti u AI sustavu, dešifriranje šifri i hakiranje računalnih terminala. Programer koristi svoje znanje o Morseovom kodu i drugim dešifrirajućim tehnikama kako bi riješio složene zagonetke. On je također odgovoran za analizu digitalnih tragova i simbola koje AI ostavlja iza sebe. Njegove vještine omogućuju timu da probije sigurnosne protokole, dekodira skrivene poruke i koristi šablone za otključavanje važnih informacija. Također, krasi ga sposobnost interpretacije podataka i korištenje matematičkih operacija za rješavanje zagonetki.

**Umjetna inteligencija (AI)** je antagonist u igri i glavni uzrok problema s kojima se suočavaju Inženjer i Programer. AI je preuzeo kontrolu nad prostorima FOI-a, infiltrirajući se u sve predmete i sustave u laboratoriju. AI je zaključao glavni likove u futurističkoj sobi i njihovog trećeg kolegu u maloj, zaštićenoj prostoriji, te je postavio niz zagonetki kako bi ih držao zarobljenima. AI je namjerno rasporedio predmete i sakrio tragove koji vode do rješenja, koristeći napredne algoritme kako bi stvorio izazovne prepreke. Također, AI koristi manipulacije u stvarnom vremenu, poput generiranja nizova emojija na ekranu koji predstavljaju matematičke operacije, blokiranja disketnih pogona s kodiranim porukama, kreiranja ritmičnih Morseovih kodova, postavljanje binarnih zapisa na radio te zaključavanja datoteka na računalima koje zahtijevaju specifične šifre za pristup.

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
Igraća konzola je mala i modernog izgleda, s tamnosivim kućištem. Ima ekran na dodir, tipke ispod ekrana, i utor za diskete.
* **Zagonetka**: Skeniranjem markera, prikazuje se model igraće konzole s zaglavljenom disketom. Dešifriranjem teksta napisanog čudnim pismom koristeći kameru mobitela i gledanjem teksta iz određenog kuta, dolazi se do lozinke.
* **Poveznica na model**: https://opengameart.org/content/sci-fi-hand-scanner 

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

Za razvoj igre "Ctrl+Escape: Back to Start" koristili smo operacijski sustav Ubuntu i aplikaciju Visual Studio Code. Naša AR escape room igra je multiplayer iskustvo koje se pokreće online putem naše vlastite web stranice. Poslužitelj pokreće web aplikaciju koja integrira camera feed u kojem je ugrađena AR aplikacija. Ova aplikacija prepoznaje markere i prikazuje određene 3D modele koji predstavljaju ključne predmete u igri. Naša web aplikacija pokreće se preko FOI servera, osiguravajući stabilno i sigurno okruženje za sve korisnike. Web aplikacija je razvijena koristeći moderne web tehnologije, uključujući HTML, CSS i JavaScript. 

Jedna od ključnih tehnologija korištenih za razvoj web stranica je Flask, Python framework koji omogućuje jednostavnu i brzu izradu web aplikacija. Flask je omogućio integraciju s našom bazom podataka, implementaciju API-ja i izgradnju cjelokupnog backenda aplikacije. Python u Flusku pružio je alate za upravljanje logikom igre i korisničkim podacima.

AR komponenta igre razvijena je koristeći AR.js, biblioteku koja omogućava jednostavnu integraciju proširene stvarnosti unutar web preglednika. Kada korisnici pristupe web stranici i omoguće pristup kameri, AR.js prepoznaje unaprijed definirane markere u stvarnom svijetu i prikazuje pripadajuće 3D modele.

### 6.2. PLATFORME

Igra "Ctrl+Escape: Back to Start" bit će objavljena na nekoliko ključnih platformi kako bi bila dostupna širokoj publici i omogućila igračima jednostavan pristup iz različitih uređaja.

Prva platforma na kojoj će igra biti dostupna je web preglednik. Web aplikacija igre razvijena je tako da se može pokretati izravno unutar bilo kojeg modernog web preglednika, kao što su Google Chrome i Mozilla Firefox. Korištenjem web tehnologija kao što su HTML, CSS, JavaScript i AR.js, omogućili smo da igra bude lako dostupna bez potrebe za preuzimanjem ili instaliranjem dodatnog softvera. Igrači jednostavno posjete našu web stranicu, omoguće pristup kameri i odmah mogu započeti s igranjem AR Escape room-a. Ovo osigurava široku kompatibilnost s raznim operativnim sustavima, uključujući Windows, macOS, Linux, iOS i Android.

Druga platforma na kojoj će igra biti objavljena je mobilni uređaj. Mobilni korisnici će moći pristupiti igri putem svojih mobilnih preglednika, a prilagođeni dizajn osigurava da su svi elementi igre responzivni i prilagođeni manjim ekranima.

Kako bismo osigurali da igra može podržati zajedničko igranje i suradnju među igračima, igra će biti hostana na našim poslužiteljima unutar infrastrukture Fakulteta organizacije i informatike (FOI). To omogućuje komunikaciju između igrača, praćenje njihovog napretka i pohranu podataka u stvarnom vremenu.

Pored toga, igra će biti objavljena na itch.io, popularnoj platformi za distribuciju digitalnih videoigara. Objavljivanjem na itch.io osiguravamo da igra bude dostupna širokoj publici, odnosno mogućnost lakšeg pristupa web aplikaciji. 


### 6.3. SUSTAVSKI ZAHTJEVI

Za optimalno funkcioniranje igre "Ctrl+Escape: Back to Start", potrebno je zadovoljiti određene sustavske zahtjeve koji obuhvaćaju strojnu opremu, programsku opremu i mrežnu opremu.

Što se tiče strojne opreme, ključni element je poslužitelj na kojem će se pokretati web aplikacija za AR. Ovaj poslužitelj mora biti dovoljno snažan da podrži obradu zahtjeva u stvarnom vremenu, upravljanje bazom podataka i komunikaciju između više igrača. Osim poslužitelja, potreban je i niz fizičkih markera koji će se koristiti u igri. Ovi markeri moraju biti jasno oblikovani i označeni kako bi ih AR aplikacija mogla prepoznati. Markeri će biti isprintani na papiru te trebaju biti postavljeni na strateškim mjestima unutar igraće površine kako bi omogućili optimalnu interakciju igrača s AR aplikacijom. 

Za programsku opremu koristi se sustav poslužitelja Ubuntu. Web aplikacija je razvijena u Visual Studio Code, koristeći moderne web tehnologije kao što su HTML, CSS i JavaScript. Backend aplikacija upravlja pomoću Flask frameworka za Python. 

Korištenje mrežne opreme ključno je za nesmetani rad igre. Poslužitelj mora biti povezan s pouzdanim internetskim pristupom, s propusnim opsegom dovoljno velikim da podnese višestruke istovremene korisnike bez gubitka performansi.


## <br> 7. PLAN RAZVOJA (Karlo Jagar)

Plan razvoja igre "Ctrl+Escape: Back to Start" detaljno opisuje ključne faze projekta, vremenske rokove, potrebne resurse, financijske aspekte te analizu potencijalnih rizika. Cilj ovog plana je osigurati da se projekt razvija unutar zadanih rokova i budžeta, uz visokokvalitetan ishod koji zadovoljava potrebe i očekivanja korisnika

### 7.1. KLJUČNE TOČKE

#### 7.1.1. PLANIRANJE I ISTRAŽIVANJE (OŽUJAK)

* **Definiranje ciljeva i zahtjeva igre:** Razvoj jasne vizije igre i definiranje ciljeva koji se žele postići. Sastanak s ključnim interesnim stranama kako bi se definirali osnovni zahtjevi i funkcionalnosti. Dokumentacija koja opisuje osnovne elemente igre, uključujući gameplay, vizualne elemente, zvukove i interakcije. <br>
* **Istraživanje dostupnih tehnologija:** Pregled postojećih AR tehnologija, poput AR.js i drugih potencijalnih alata za proširenu stvarnost. Analiza kompatibilnosti različitih preglednika i uređaja s ciljem odabira najprikladnijih tehnologija. Procjena potrebnih resursa za integraciju AR tehnologija u web aplikaciju. <br>
* **Izrada detaljnog plana projekta:** Sastavljanje sveobuhvatnog plana projekta s jasnim vremenskim rokovima i zadacima za svaki član tima. Identifikacija ključnih faza razvoja, uključujući planiranje, razvoj prototipa, implementaciju, testiranje i lansiranje. Izrada procjene potrebnih resursa, uključujući ljude, tehnologiju i financije. <br>
* **Sastavljanje tima i definiranje uloga:** Formiranje interdisciplinarnog tima koji uključuje programere, dizajnere, zvučne inženjere i marketinške stručnjake. Jasno definiranje uloga i odgovornosti svakog člana tima kako bi se osiguralo učinkovit rad i komunikacija. <br>

#### 7.1.2. RAZVOJ PROTOTIPA (OŽUJAK - TRAVANJ)

* **Razvoj osnovnog AR modela:** Implementacija osnovnih funkcionalnosti AR aplikacije, uključujući prepoznavanje markera i prikaz 3D modela. Izrada jednostavnog prototipa koji će poslužiti kao osnova za daljnji razvoj. <br>
* **Implementacija inicijalnih zagonetki:** Razvoj i testiranje prvih zagonetki koje će se koristiti u igri, s fokusom na interaktivnost i izazovnost. Integracija zagonetki s AR modelom kako bi se osigurala kohezivna igra. <br>
* **Testiranje prototipa:** Provođenje testiranja s manjom grupom korisnika kako bi se prikupile povratne informacije o prototipu. Analiza povratnih informacija i identifikacija područja za poboljšanje. <br>
* **Iteracija na temelju povratnih informacija:** Provođenje iterativnog procesa poboljšanja prototipa na temelju povratnih informacija korisnika. Implementacija potrebnih promjena i optimizacija kako bi se osiguralo bolje korisničko iskustvo. <br>

#### 7.1.3. RAZVOJ I IMPLEMENTACIJA (TRAVANJ - SVIBANJ)

* **Proširenje prototipa:** Dodavanje novih zagonetki, AR elemenata i interakcija kako bi se proširio prototip. Razvoj svih planiranih funkcionalnosti igre, uključujući sustav za više igrača. <br>
* **Optimizacija performansi:** Poboljšanje performansi web aplikacije i AR komponenti kako bi se osigurala glatka igra na različitim uređajima. Provođenje testiranja performansi i optimizacija koda kako bi se smanjila latencija i poboljšala stabilnost. <br>
* **Razvoj sučelja za više igrača:** Implementacija komunikacijskih kanala i mehanizama za suradnju među igračima. Testiranje i optimizacija sustava za više igrača kako bi se osiguralo glatko iskustvo za sve korisnike. <br>
* **Integracija zvuka i glazbe:** Dodavanje zvučnih efekata i glazbe kako bi se poboljšalo iskustvo igranja. Testiranje i optimizacija zvučnih elemenata kako bi se osigurala visoka kvaliteta zvuka. <br>
* **Testiranje na različitim platformama:** Provođenje testiranja na desktop i mobilnim uređajima kako bi se osigurala kompatibilnost. Identifikacija i ispravljanje problema specifičnih za određene platforme. <br>

#### 7.1.4. TESTIRANJE I POLIRANJE (SVIBANJ - LIPANJ)

* **Beta testiranje:** Lansiranje beta verzije igre i prikupljanje povratnih informacija od korisnika. Provođenje detaljne analize povratnih informacija i identifikacija ključnih problema. <br>
* **Ispravljanje bugova:** Identifikacija i ispravljanje tehničkih problema i bugova kako bi se osigurala stabilnost igre. Provođenje iterativnog testiranja kako bi se osigurala visoka kvaliteta konačne verzije igre. <br>
* **Optimizacija korisničkog sučelja:** Poboljšanje korisničkog sučelja i iskustva igranja (UX) kako bi se osigurala intuitivna i ugodna igra. Provođenje testiranja korisničkog sučelja i implementacija potrebnih promjena. <br>
* **Poliranje grafika i animacija:** Dovršavanje grafičkih elemenata i animacija za konačnu verziju igre. Provođenje testiranja vizualnih elemenata i optimizacija kako bi se osigurala visoka kvaliteta grafike. <br>

#### 7.1.5. LANSIRANJE I PODRŠKA (LIPANJ)

* **Postavljanje igre na platforme:** Objavljivanje igre na web stranici, itch.io i drugim odabranim platformama. Osiguravanje da je igra dostupna i lako pristupačna korisnicima na različitim uređajima. <br>
* **Marketinške aktivnosti:** Provođenje promotivnih kampanja kako bi se povećala vidljivost igre. Korištenje različitih kanala, uključujući društvene mreže, PR članke i influencer marketing. <br>
* **Tehnička podrška korisnicima:** Pružanje tehničke podrške korisnicima i rješavanje problema nakon lansiranja. Implementacija sustava za praćenje i odgovaranje na povratne informacije korisnika. <br>
* **Praćenje povratnih informacija:** Prikupljanje povratnih informacija korisnika i izdavanje ažuriranja kako bi se unaprijedila igra. Provođenje kontinuiranog praćenja performansi igre i implementacija potrebnih poboljšanja. <br>

### 7.2. PREGLED PRORAČUNA

#### 7.2.1. TROŠKOVI RAZVOJA

* **Tehnološki troškovi:** Troškovi za poslužitelje, razvojne alate i licence za softver. Procjena troškova za nabavku potrebne opreme i softverskih licenci. <br>
* **Prototipiranje:** Troškovi za ispis markera, razvoj i testiranje prototipa. Procjena troškova materijala i resursa potrebnih za prototipiranje. <br>

#### 7.2.2. TROŠKOVI MARKETINGA

* **Promocija na društvenim mrežama:** Troškovi za kampanje na platformama kao što su Facebook, Instagram, X i TikTok. Procjena troškova za izradu i objavljivanje promotivnih sadržaja. <br>
* **Influencer marketing:** Troškovi suradnje s gaming influencerima i tehnološkim blogerima. Procjena troškova za honorare influencera i troškove organizacije promotivnih događaja. <br>
* **PR aktivnosti:** Troškovi za PR članke, recenzije i suradnje s medijima. Procjena troškova za izradu i distribuciju PR materijala. <br>

#### 7.2.3. OPERATIVNI TROŠKOVI

* **Hosting i infrastruktura:** Troškovi za održavanje servera i mrežne infrastrukture. Procjena troškova za hosting i mrežne usluge. <br>
* **Podrška korisnicima:** Troškovi za pružanje tehničke podrške korisnicima. Procjena troškova za tim za podršku i alate za praćenje korisničkih upita. <br>

#### 7.2.4. NEPLANIRANI TROŠKOVI

* **Rezerva za nepredviđene troškove:** Sredstva za nepredviđene troškove tijekom razvoja ili nakon lansiranja. Procjena rezerve na temelju ukupnog proračuna i potencijalnih rizika. <br>

### 7.3. ANALIZA RIZIKA

#### 7.3.1. TEHNIČKI RIZICI

* **Neispravnost AR tehnologije:** Rizik da AR komponenta ne funkcionira ispravno na svim uređajima, što može negativno utjecati na korisničko iskustvo. Plan za ublažavanje je provođenje temeljitog testiranja na različitim uređajima i operativnim sustavima kako bi se identificirali i ispravili potencijalni problemi. <br>
* **Problemi s kompatibilnošću:** Rizik od problema s različitim preglednicima i operativnim sustavima, što može ograničiti dostupnost igre. Plan za ublažavanje je korištenje standardiziranih tehnologija i alata koji osiguravaju široku kompatibilnost te kontinuirano testiranje. <br>

#### 7.3.2. ORGANIZACIJSKI RIZICI

* **Nedostatak resursa:** Rizik da tim neće imati dovoljno resursa ili vremena za dovršetak projekta prema planu. Plan za ublažavanje je precizno planiranje resursa i postavljanje realnih rokova, uz kontinuirano praćenje napretka projekta. <br>
* **Komunikacijski problemi:** Rizik od poteškoća u koordinaciji i komunikaciji unutar tima, što može dovesti do kašnjenja ili nesporazuma. Plan za ublažavanje je implementacija učinkovitih alata za komunikaciju i redoviti sastanci tima kako bi se osiguralo jasno i pravovremeno prenošenje informacija. <br>

#### 7.3.3. TRŽIŠNI RIZICI

* **Niska prihvaćenost na tržištu:** Rizik da igra neće biti dobro prihvaćena od strane korisnika, što može utjecati na uspjeh projekta. Plan za ublažavanje je provođenje temeljitog istraživanja tržišta i testiranje prototipa kako bi se osiguralo da igra zadovoljava potrebe i očekivanja ciljane publike. <br>
* **Konkurencija:** Rizik od prisutnosti drugih sličnih igara na tržištu koje mogu umanjiti našu tržišnu prednost. Plan za ublažavanje je razvijanje jedinstvenih i inovativnih elemenata igre koji će je izdvojiti od konkurencije te kontinuirano praćenje tržišnih trendova.

#### 7.3.4. FINANCIJSKI RIZICI
 
* **Prekoračenje proračuna:** Rizik da troškovi premaše predviđeni proračun, što može dovesti do financijskih problema. Plan za ublažavanje je detaljno planiranje proračuna i redovito praćenje troškova kako bi se osiguralo da se projekt razvija unutar zadanih financijskih okvira. <br>

* **Nedostatak financijskih sredstava:** Rizik od nedostatka financijskih sredstava za dovršetak projekta, što može ugroziti razvoj i lansiranje igre. Plan za ublažavanje je osiguranje alternativnih izvora financiranja, kao što su crowdfunding kampanje ili partnerstva, te stvaranje rezerve za nepredviđene troškove. <br>



## <br> 8. MARKETING I MONETIZACIJA (Paula Narančić)

### 8.1. MARKETINŠKA STRATEGIJA
Naša AR Escape Room igra usmjerena je na različite demografske skupine, uključujući ljubitelje escape room igara, tehnološke entuzijaste i obitelji koje traže interaktivne igre za zajedničko sudjelovanje. Kako bismo dosegli ove korisnike, osmislili smo raznolike promotivne aktivnosti.

Društvene mreže su ključne za dosezanje naše ciljane publike. Planiramo redovito objavljivati sadržaj koji prikazuje jedinstvenost naše igre, uključujući kratke videozapise koji demonstriraju AR iskustvo i interakciju s igrom. Korištenje platformi kao što su Facebook, Instagram, X i TikTok omogućit će nam da dosegnemo široku publiku. Na TikToku ćemo organizirati izazove pod hashtagom #AREscapeChallenge, potičući korisnike da dijele svoje iskustvo igranja.

Influencer marketing bit će važan aspekt naše strategije. Partnerstvo s popularnim gaming influencerima omogućit će nam da dosegnemo širu publiku i iskoristimo njihovu vjerodostojnost kako bismo povećali povjerenje u našu igru. Suradnja s tehnološkim blogerima i portalima za recenzije i članke o igri dodatno će proširiti svijest o našoj igri.

Planiramo ponuditi besplatnu demo verziju igre kako bismo potaknuli korisnike da isprobaju igru prije nego što se odluče na kupnju. Organizirat ćemo događaje uživo i online turnire s atraktivnim nagradama kako bismo potaknuli zajednicu na sudjelovanje i natjecanje. Ovi događaji ne samo da će povećati angažman korisnika, već će također poslužiti kao platforma za dobivanje povratnih informacija i daljnje unapređenje igre.

PR članci i recenzije na gaming portalima i blogovima pomoći će nam u širenju svijesti o igri i privlačenju novih korisnika. Suradnja s medijima omogućit će nam da dosegnemo specifične segmente publike koji su zainteresirani za AR igre. Planiramo aktivno slati priopćenja za javnost i organizirati intervjue s ključnim članovima našeg tima kako bismo osigurali medijsku pokrivenost i povećali vidljivost naše igre.

Prezentacije na gaming sajmovima i konferencijama omogućit će nam da igru predstavimo širokoj publici uživo. Organizirat ćemo i lokalne evente i AR radionice gdje potencijalni korisnici mogu isprobati igru i dobiti detaljniji uvid u njezine značajke. Ovi događaji također pružaju priliku za umrežavanje s drugim profesionalcima iz industrije i potencijalnim partnerima.

### 8.2. STRATEGIJA MONETIZACIJE

Naša strategija monetizacije prilagođena je studentskom projektu, s ciljem stvaranja održivog modela prihoda koji je jednostavan za implementaciju i prihvatljiv korisnicima. Igra će biti dostupna za jednokratnu kupnju po cijeni od 4,99 EUR, što će korisnicima omogućiti pristup svim osnovnim sadržajima igre. Ova cijena je pristupačna za širu publiku, posebno za studente. 

Ponudit ćemo nekoliko opcija kupnje unutar aplikacije kako bismo korisnicima omogućili dodatne pogodnosti bez visokih troškova:

* Paketi zagonetki: Novi paketi zagonetki koji će obogatiti igru, po cijeni od 0,99 EUR po paketu.
* Paketi hintova: Paketi hintova koji će korisnicima pomoći u rješavanju teških zagonetki, po cijeni od 0,49 EUR po paketu.


Integrirat ćemo nenametljive oglase između razina igre kako bismo generirali dodatni prihod bez narušavanja korisničkog iskustva. Korisnici će imati opciju uklanjanja oglasa putem jednokratne kupnje unutar aplikacije po cijeni od 1,99 EUR.

Poticat ćemo korisnike koji uživaju u igri da podrže razvoj projekta putem dobrovoljnih donacija. Integrirat ćemo opciju donacija unutar aplikacije i na našoj web stranici, omogućujući korisnicima da podrže daljnji razvoj igre u iznosima po njihovom izboru.

Kombinacija ovih monetizacijskih strategija omogućit će nam da ostvarimo prihode potrebne za održavanje i razvoj igre, dok istovremeno nudimo korisnicima pristupačne i fleksibilne opcije.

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
- PR - Public Relations

### 9.4. DNEVNIK PROMJENA
- v1.0 (21.5.2024) - Kreirana struktura dokumenta i dodane licence za sve korištene modele unutar projekta. Napisani tekstovi za dijelove 2. Igranje, 2.1. Osnovne mehanike i 2.2. Progresija te dodani novi pojmovi u rječnik.
- v1.1 (22.5.2024) - Opisani vizuali igre.
- v1.2 (24.5.2024) - Opisan narativ igre.
- v1.3 (25.5.2024) - Opisani izazovi i nagrade unutar igre.
- v1.4 (26.5.2024) - Opisani marketing i monetizacija te dodana rješenja za sve zagonetke.
- v1.5 (27.5.2024) - Opisane postavka svijeta igre te likovi i njihove uloge u igri. Nabrojani strojevi igre korišteni za razvoj, platforme na kojima će igra biti objavljena i sustavski zahtjevi za igru.
- v1.6 (6.6.2024) - Ispravljene i usklađene sve zagonetke videoigre. Opisano sučelje i korisničko iskustvo.
- v1.7 (7.6.2024) - Opisan plan razvoja igre.
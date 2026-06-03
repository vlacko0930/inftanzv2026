# ZV tételek

## A1. Tétel: Eszközök és gépek működése. Jelek definíciója. Analóg és digitális jelek, Korszerű elektronikus eszközök felépítésének blokkvázlata. Szenzorok fogalma és ezek illesztése. Jelkondicionálás. A/D konverzió. Mintavételezés, mintavételi törvény.

FORRÁS: Az informatika műszaki alkalmazásai informatikusoknak ea. jegyzet

- Teljesítményelektronika, szenzorok, működtető egységek, vezérlőegység, felhasználói interfész

```mermaid

flowchart TD
    PE["Teljesítmény elektronika"]

    SZ["Szenzorok"]
    MU["Működtető egységek"]
    VE["Vezérlő egység"]
    FI["Felhasználói interfész"]

    PE --> SZ
    PE --> VE
    PE --> MU

    SZ --> VE
    VE --> MU

    VE <--> FI

```

- **Jel**: fizikai mennyiség, amely egy fizikai rendszer állapotát írja le valamely más fizikai mennyiség függvényeként
    - Általában idő függvényében vizsgáljuk
    - értékkészlet: amplitúdó
    - információt hordoz
    - értelmezési tartományuk és értékkészletük alapján osztályozzuk

- **Analóg és digitális jelek**:
    - Analóg: ÉK, ÉT folytonos
    - Diszkrét: ÉK, ÉT diszkrét

- **Determinisztikus és sztochasztikus jelek**:
    - Determinisztikus: múltbeli viselkedésből és jelenkori értékből meg tudjuk határozni a jövőbeli viselkedést
    - Sztochasztikus: determinisztikus ellentéte

- Zaj

- **Jelek osztályozása**
    - Determinisztikus jelek
        - Nem periodikus jelek
            - Kvázi periodikus jelek
            - Tranziens jelek
        - Periodikus jelek
            - Szinuszos jelek
            - Általános periodikus jelek
    - Sztochasztikus jelek
        - Stacionárius jelek
        - Nemstacionárius jelek

- **Eszközök, gépek működése**
    - Külső jelek -> jelátalakítás -> gépi feldolgozás -> jelátalakítás -> beavatkozás
    - Matematikai műveletekkel írható le
    - Jelek - változók
    - Információnyerés a jelekből - műveletek, egyenletek
    - Előnyök
        - Jeleken végezhető műveletek széles köre
        - A feldolgozás a leghatékonyabb, rugalmas
        - Azonos hardver, bővíthető funkciók
        - Tárolás, másolás
        - Továbbítás: vezetékes, vezetéknélküli, helyi, távoli

- **Korszerű elektronikus eszközök felépítésének blokkvázlata**
    - Külső jelek -> szenzor -> jelkondicionálás -> A/D konverter -> processzor és szoftver -> D/A konverter -> jelkondicionálás -> aktuátor -> hatás

- **Szenzorok fogalma és ezek illesztése**
    - Jelátalakítók (érzékelők, szenzorok)
    - Valamilyen fizikai jelet (erő, fény, hang, hőmérséklet) a jel nagyságával arányos analóg elektromos jellé alakít.
    - Unipoláris, bipoláris

- **Jelkondicionálás**
    - Erősítéssel vagy csillapítással a megfelelő intenzitású analóg jel előállítása
    - **Szűrés**

- **A/D konverzió**
    - Z = (U*2^b)/Uref + 0.5
        - Z: konvertált adat
        - Uref: referencia feszültség
        - b: konvertált adat
    - paraméterei
        - referencia feszültség
        - teljes tartomány
        - felbontás
        - legkisebb szignifikáns bit
        - sávszélesség
        - mintavételi frekvencia
        - konverziós idő
    - Átalakítás
        - mintavételezés - az idő tengely diszkretizálása
            - adott időnként kiolvassuk az analóg jel értékét
            - alulmintavételezés: a mintavételezett jelből az eredeti jel nem állítható elő
            - **Mintavételi tétel: fmintavétel >= 2 fmax**
        - kvantálás - az amlitúdó diszkretizálása
        - kódolás - a kvantált amplitúdó érték bináris számmá alakítása

## A2. tétel: Szoftver-vezérelt mérés. Analóg jelek mérése mikrovezérlővel, Sorosvonali kommunikáció, Digitális szűrő fogalma, Konvolúciós szűrők: mozgóátlag, FIR, medián.

FORRÁS: Az informatika műszaki alkalmazásai informatikusoknak ea. jegyzet

- **Szoftver-vezérelt mérés (Jel akvizíció)**,
    - Célja: az adatvesztés elkerülése a folyamatos működés során.
    - **Megszakítás (interrupt) vezérelt működés**: a rendszer egyik időzítőjét (timer) a kívánt mintavételi frekvenciára programozzuk.
    - Az időzítő minden aktiválásakor az A/D konverter regiszterében lévő értéket egy **körkörös FIFO (First-In-First-Out) pufferba** helyezzük.
    - A főprogram folyamatosan fut, és ellenőrzi, hogy van-e érvényes, feldolgozandó adat a FIFO-ban.

- **Analóg jelek mérése mikrovezérlővel**
    - A mikrovezérlők beépített (vagy külső) A/D konvertereket használnak a feszültségszintek beolvasására.
    - Tipikus szoftveres megvalósítás (pl. Arduino környezetben): a bemeneti analóg érték beolvasása egyszerű függvényhívással történik (pl. `analogRead(A0)`), ami az analóg jelet egy arányos egész számmá alakítja.

- **Sorosvonali kommunikáció**,,,
    - Az információt **bitenként, sorban egymás után** továbbítjuk (szemben a párhuzamossal, ahol bitcsoportok mennek egyszerre).
    - Két fő eszköz kommunikál: **Adó (Transmitter - TX)** és **Vevő (Receiver - RX)**.
    - **Kommunikációs rétegek**: Fizikai (csatlakozók, vezetékek), Elektromos (feszültségszintek), Logikai (0 és 1 feszültsége), Adat (sebesség, adatcsomag), Alkalmazási (sorrend).
    - Technológiai példák: RS232, RS485, USB, SPI, I2C.

```mermaid
flowchart LR
    subgraph M1 [Mikrovezérlő 1]
        TX1[TX - Adó]
        RX1[RX - Vevő]
    end

    subgraph M2 [Mikrovezérlő 2 / Eszköz]
        TX2[TX - Adó]
        RX2[RX - Vevő]
    end

    TX1 -- Soros adat --> RX2
    TX2 -- Soros adat --> RX1
```

- **Szinkron és Aszinkron átvitel**
    - **Szinkron**: Adó és vevő szinkronban marad a blokk átadása alatt, külön órajel (Clock) vezetéket használnak.
    - **Aszinkron**: Saját órajelet használnak, csak egy karakter idejére szinkronizálnak. (Ilyen pl. az RS232).

- **RS232 protokoll paraméterei**,,
    - **Baud Rate (Átviteli sebesség)**: Időegység alatt átvitt bitek száma (bps), pl. 9600, 115200.
    - **Adatkeret**: 
        - **Start bit**: jelzi az adás kezdetét (mindig alacsony szintű átmenet, lefutó él).
        - **Adatbitek**: 5, 6, 7 vagy 8 bit.
        - **Paritás bit**: opcionális hibadetektáló bit (Páros/Páratlan/Nincs).
        - **Stop bit**: az átvitel végét jelzi (1, 1.5 vagy 2 bit hosszúságú).

- **Digitális szűrő fogalma**
    - Olyan algoritmus/eljárás, mely a bemenő $x_n$ (digitalizált) számsorozatot $y_n$ kimenő számsorozattá alakítja.
    - Célja a jelben lévő zaj csökkentése, a jel-zaj viszony javítása.
    - Időtartománybeli vagy frekvenciatartománybeli működésre optimalizálható.

- **Konvolúció fogalma**
    - Két adatsor matematikai művelete, a jelfeldolgozásban lényegében **az átlag fogalmának általánosítása**. 
    - Egy kisebb súlyfüggvény (kernel) "végigcsúszik" az időtengelyen a bemeneti jelen, és minden pillanatban egy új értéket állít elő.

- **Szűrőtípusok (Mozgóátlag, FIR, Medián)**
    - **FIR szűrők (Véges válaszidejű - Finite Impulse Response)**:
        - Rendelkezik egy $a[N]$ vektorral, ami a konvolúció magfüggvénye (kernel), az $N$ szám a konvolúció fokszáma. A kimenet a kernel és a bemenet szorzataiból áll elő. (Ide tartozik pl. a Gauss-szűrő is).
    - **Mozgóátlag szűrő (Moving Average)**,:
        - A FIR szűrő egy specifikus formája. A jelben minden egyes pontot egy adott sugarú környezetének **átlagával** helyettesít.
        - Kiválóan alkalmas a **véletlen zaj** kiszűrésére (mivel a véletlen zaj átlaga hosszútávon a nullához tart).
    - **Medián szűrő**,:
        - Nem klasszikus matematikai konvolúció, hanem sorrendi statisztika.
        - A szűrő minden bejegyzést kicserél a szomszédságának **medián** értékére.
        - **Medián**: a nagyság szerint sorba rendezett adatok közül a középső érték (amely az adatokat két egyenlő részre osztja). Hatékony az extrém, kiugró zajok (tüskék) eltávolítására.

## A3. tétel: A számítógép felépítése. Perifériák, háttértárak, mobil eszközök, digitalizáló eszközök, távmunka eszközei, hálózati eszközök ergonomikus és biztonságos használata. Fájlok továbbításának lehetőségei digitális eszközök között. Számítógépek és mobil eszközök operációs rendszerei (használat, beállítások, segédprogramok), állományok típusai, szervezése, műveletei, felhőszolgáltatások igénybevétele. Jogosulatlan hozzáférések és digitális kártevők elleni védekezés.

Forrás: https://marrk.me/book/informatika_tetelek.pdf + saját gondolatok

- **A számítógép felépítése**
    - A mai számítógépek továbbra is a **Neumann-elvek** alapján működnek: teljesen elektronikus működés, kettes számrendszer használata, belső memória (adatok és programok együttes tárolása), soros utasítás-végrehajtás, és univerzális felhasználhatóság.
    - **A Neumann-elvű számítógép elvi felépítése**:
        - **CPU (Központi feldolgozó egység)**: Az adatok feldolgozását és a számítógép irányítását végzi. Fő részei:
            - **ALU (Aritmetikai és Logikai Egység)**: A számítási és logikai műveletekért felel.
            - **CU (Vezérlő egység)**: A részegységek munkáját hangolja össze.
            - **Regiszterek**: A processzorba beépített, rendkívül gyors elérésű, átmeneti tárolók.
            - **Cache (Gyorsítótár)**: A gyakran használt adatok és programrészek gyors elérését biztosítja.
        - **Operatív tár (Memória)**: 
            - **RAM (Random Access Memory)**: Írható és olvasható, az éppen futó programokat és adataikat tárolja. Áramszünet esetén tartalma elvész.
            - **ROM (Read Only Memory)**: Csak olvasható memória, amely áramellátás nélkül is megőrzi a benne tárolt alapvető indítási programokat (pl. BIOS).
        - **Buszrendszer**: A CPU-t, a memóriát és a perifériákat összekötő vezetékrendszer (adatbusz, címbusz, vezérlőbusz).

```mermaid
flowchart TD
    CPU["Központi Feldolgozó Egység (CPU)"]
    CU["Vezérlő egység (CU)"]
    ALU["Aritmetikai-logikai egység (ALU)"]
    MEM["Operatív tár (Memória)"]
    IN["Bemeneti perifériák (Input)"]
    OUT["Kimeneti perifériák (Output)"]
    HATT["Háttértárak (I/O)"]

    CPU --- CU
    CPU --- ALU
    CU <--> MEM
    ALU <--> MEM

    IN --> CPU
    CPU --> OUT
    CPU <--> HATT
```

- **Perifériák, háttértárak, mobil eszközök, digitalizáló eszközök**
    - **Bemeneti (Input) eszközök**: Az adatok gépbe vitelére szolgálnak. Pl. billentyűzet, egér, touchpad, érintőképernyő, joystick.
    - **Kimeneti (Output) eszközök**: Az adatok megjelenítését végzik. 
        - **Monitorok**: Szabványos kimeneti eszköz. Fajtái: CRT (katódsugárcsöves, ma már elavult), LCD (folyadékkristályos), TFT, LED. Paraméterei: felbontás (pl. FullHD 1920x1080), képátló, frissítési frekvencia.
        - **Nyomtatók**: Mátrix (tűs), tintasugaras (folyékony tinta), lézer (poralapú festék ráégetése), hőnyomtatók (blokkok), 3D nyomtatók.
    - **Digitalizáló eszközök**: Analóg jeleket alakítanak digitálissá (mintavételezés, kvantálás, kódolás révén).
        - Szkenner (lapolvasó): raszteres képet állít elő, felbontását DPI-ben mérjük.
        - Digitális fényképezőgép, videokamera, mikrofon.
    - **Háttértárak (I/O)**: Adatok tartós, áramszünetet is túlélő tárolása.
        - **Mágneses**: HDD (Hard Disk Drive) - sávokból, cilinderekből és szektorokból épül fel.
        - **Félvezető (Flash/SSD)**: SSD, pendrive, memóriakártya - mozgó alkatrész nélküli, tranzisztorokon alapuló, rendkívül gyors tárolók.
        - **Optikai**: CD (700 MB), DVD (4,7 GB), Blu-Ray (25-50 GB) - lézersugárral olvasható bemélyedésekkel rögzítik az adatokat.
    - **Mobil eszközök**: A negyedik generáció óta a hordozható gépek (laptop, notebook, tablet, okostelefon) rohamosan fejlődnek, feladatuk a mobilitás és az internet folyamatos elérésének biztosítása.

- **Távmunka eszközei, hálózati eszközök ergonomikus és biztonságos használata**
    - **Távmunka**: A számítógépes hálózatok (LAN, WAN, VPN) és az internet teszik lehetővé. Használatához hálózati kártya, modem, router vagy vezeték nélküli (Wi-Fi) kapcsolódás szükséges. Eszközei az elektronikus levelezés, VoIP (pl. Skype, videokonferencia) és az FTP.
    - **Ergonómia és biztonság**: Az 50/1999. (XI. 3.) EüM rendelet szabályozza a képernyő előtti munkavégzést.
        - Fizikai panaszok (szem, gerinc, csukló) és pszichés ártalmak (stressz, függőség) léphetnek fel.
        - Szabályok: óránként 10 perc szünet, megfelelő megvilágítás (tükröződésmentes, természetes fény), állítható, stabil munkaszék, a monitor szemmagasság alatt történő elhelyezése, ergonomikus billentyűzet.

- **Fájlok továbbításának lehetőségei digitális eszközök között**
    - **Fizikai adathordozók**: Pendrive-ok, külső merevlemezek fizikai csatlakoztatásával (USB).
    - **Hálózati megoldások**:
        - **E-mail csatolmány (Attachment)**: Kisebb állományok (dokumentumok, képek) csatolása az elektronikus levélhez.
        - **FTP (File Transfer Protocol)**: Kliens-szerver alapú fájlátvitel, amely alkalmas nagy állományok le- és feltöltésére az interneten.
        - **P2P (Peer-to-peer / Torrent)**: Egyenrangú gépek hálózata, ahol a felhasználók egymás között cserélik a darabolt fájlokat.
        - **Helyi hálózat (LAN)**: Megosztott mappákon keresztüli fájlmásolás, amit pl. a Samba szerver szolgáltat.

- **Számítógépek és mobil eszközök operációs rendszerei (használat, beállítások, segédprogramok)**
    - Az **operációs rendszer (OS)** a hardver erőforrásait (memória, processzor, perifériák) kezelő, és a programok számára egységes környezetet (virtuális gépet) biztosító szoftver.
    - **Struktúrája**: 
        - Rendszermag (Kernel): a hardver közvetlen kezelése.
        - Felhasználói felület (Shell): Karakteres (CLI) vagy grafikus (GUI) kapcsolat a felhasználóval.
    - **Feladatai**: Fájlrendszerek kezelése, perifériák irányítása, memóriakezelés (virtuális memória, lapozófájl), folyamatvezérlés (multitasking - párhuzamos futtatás), megszakításkezelés.
    - **Segédprogramok**: 
        - Fájlkezelők (pl. Windows Intéző, Total Commander), lemezkezelők (partícionálás, formázás).
        - Tömörítők (WinRAR, Zip), melyek csökkentik a fájlok méretét veszteségmentes algoritmusokkal.
        - Vírusirtók, tűzfalak, böngészők és irodai szoftvercsomagok.

- **Állományok típusai, szervezése, műveletei**
    - **Szervezés**: A fájlrendszerek (FAT32, exFAT, NTFS a Windowsban, EXT a Linuxban) tartják számon az állományok lemezes elhelyezkedését és jogosultságait.
    - **Könyvtárszerkezet**: Hierarchikus fa-struktúra, amely a gyökérkönyvtárból indul, alkönyvtárakat és állományokat (fájlokat) tartalmaz. Hivatkozás abszolút vagy relatív elérési úttal történik.
    - **Állományok (fájlok) típusai**: A kiterjesztés határozza meg a fájl jellegét.
        - Futtatható programok: `.exe`, `.bat`.
        - Szöveges: `.txt`, `.docx`, `.odt`.
        - Multimédia: `.jpg`, `.png`, `.mp3`, `.mp4`, `.avi`.
        - Tömörített: `.zip`, `.rar`.
    - **Műveletek**: Létrehozás, átnevezés, másolás, áthelyezés, törlés, megnyitás. Fontos a helyettesítő karakterek (`*`, `?`) használata a keresés során.

- **Felhőszolgáltatások igénybevétele**
    - A modern informatikában (cloud computing) az adatok feldolgozása és tárolása egy központi szerver-komplexumban (felhőben) történik, a felhasználó csak rákapcsolódik az eszközével.
    - A felhő alapú tárhelyek (pl. Google Drive, Dropbox, OneDrive) lehetővé teszik a fájlok online mentését, szinkronizálását és megosztását, kiváltva a hagyományos adathordozókat és nagy e-mail csatolmányokat. Ezen felül elérhetők felhő alapú irodai alkalmazások is (pl. Google Dokumentumok).

- **Jogosulatlan hozzáférések és digitális kártevők elleni védekezés**
    - **Digitális kártevők fajtái**:
        - *Fájl-vírusok, Boot-vírusok, Makróvírusok*: Rátapadnak más programokra, és azok indításakor fertőznek.
        - *Trójai program*: Hasznos programnak álcázza magát, de a háttérben rombol vagy hozzáférést biztosít a támadónak.
        - *Féreg (Worm)*: Felhasználói közreműködés nélkül hálózatokon terjed.
        - *Kémprogram (Spyware)*: Személyes és banki adatok ellopására szakosodott.
        - *Adathalászat (Phishing), Social engineering*: Az emberi hiszékenységet kihasználó támadások.
    - **Védekezés módjai**,:
        - *Vírusirtó (víruspajzs)*: Keresi és megsemmisíti a károkozókat szignatúra vagy heurisztikus elemzés alapján (pl. ESET, Kaspersky). A folyamatos frissítés elengedhetetlen.
        - *Tűzfal*: Figyeli és korlátozza az internetes adatforgalmat, blokkolja a jogosulatlan behatolási kísérleteket.
        - *Titkosítás és Hitelesítés*: Felhasználónév, erős jelszavak, SSL/TLS protokollok használata a hozzáférés-ellenőrzéshez.
        - *Redundancia*: Rendszeres biztonsági mentések (Backup) készítése az adatvesztés elkerülése végett.
        - *Tudatos felhasználói magatartás*

## A4. tétel: A pedagógiai munkában és adminisztrációban használható hardver és szoftver rendszerek. Oktatószoftverek, prezentáció eszközei, tanulói nyilvántartás, elektronikus napló.

Forrás: Gemini

> A 21. század oktatásában az információs és kommunikációs technológiák (IKT) alkalmazása elengedhetetlen. A digitális eszközök nem csupán az adminisztrációs terheket csökkentik, hanem a tanítás-tanulás folyamatát is interaktívabbá, differenciálhatóbbá és a diákok számára vonzóbbá teszik. A pedagógiai munka ma már elképzelhetetlen a megfelelő hardveres infrastruktúra és a specifikus szoftverek nélkül.


- **Hardvereszközök a pedagógiai munkában**
    - **Személyi munkaeszközök:** * **Asztali számítógépek (PC) és laptopok:** A pedagógusok alapvető munkaeszközei az órai felkészüléshez, adminisztrációhoz és az óravezetéshez.
    - **Tabletek és okostelefonok:** A mobil tanulás (m-learning) eszközei, amelyek lehetővé teszik a diákok bevonását (pl. gyors kvízek, szavazások).


    - **Prezentációs és interaktív eszközök:**
        - **Projektor (kivetítő):** A digitális tananyagok vizuális megjelenítésére szolgál.
        - **Interaktív tábla (pl. SMART Board):** Lehetővé teszi a kivetített tartalmak érintéssel történő vezérlését, a digitális jegyzetelést és a tanulók közvetlen bevonását.

    - **Infrastrukturális eszközök:** Hálózati eszközök (routerek, switchek a stabil Wi-Fi-hez), nyomtatók és szkennerek a papíralapú anyagok kezeléséhez.


- **Szoftverrendszerek az oktatásban**
    - **Oktatószoftverek**
        - Az oktatószoftverek célja a tananyag átadása, a gyakoroltatás, a mérés-értékelés és a motiváció növelése.

        - **E-learning keretrendszerek (LMS - Learning Management System):** Olyan komplex platformok, ahol a tananyagok megoszthatók, a feladatok kiadhatók és értékelhetők (pl. *Google Classroom, Microsoft Teams, Moodle, CooSpace, CourseGarden*).
        - **Gyakorló és tesztelő programok:** Az ismeretek elmélyítését és visszacsatolását szolgálják. Gyakori a játékosítás (gamifikáció) alkalmazása (pl. *Kahoot!, Quizizz, Redmenta, Mentimeter, Classdojo*).
        - **Szimulációs szoftverek:** Olyan folyamatokat modelleznek, amelyeket a valóságban nehéz vagy veszélyes lenne bemutatni (pl. fizikai kísérletek, biológiai folyamatok).
        - **Digitális tananyagok és tankönyvek:** Multimédiás elemekkel (videók, animációk, hanganyagok) bővített interaktív tartalmak (pl. Magyarországon az *Okosportál / Nemzeti Köznevelési Portál, Mozabook*).

- **A prezentáció eszközei**
    - A tanári magyarázat vizuális támogatása kulcsfontosságú a figyelem fenntartásában és az információk strukturálásában.

    - **Lineáris prezentációs szoftverek:** Hagyományos, diaképekre épülő rendszerek. A legismertebb a *Microsoft PowerPoint* és a *Google Diák*. De ilyen a sli.dev, OnlyOffice, Libreoffice.
    - **Nem lineáris/Térbeli prezentációs eszközök:** A *Prezi* lehetővé teszi, hogy a bemutató egy nagy "vásznon" kapjon helyet, ahol a részletek és az egész közötti összefüggések vizuálisan jól érzékeltethetők.
    - **Vizuális tervezőplatformok:** A *Canva* segítségével a pedagógusok és diákok könnyedén készíthetnek esztétikus, infografika jellegű prezentációkat.


- **Pedagógiai adminisztráció és nyilvántartás**
    - Az oktatási intézmények működésének jogszabályi és funkcionális alapja a precíz adminisztráció, amely ma már szinte kizárólag elektronikusan zajlik. Magyarországon a köznevelésben ennek elsődleges platformja a **KRÉTA** (Köznevelési Regisztrációs és Tanulmányi Alaprendszer). Régebben volt MozaNapló és SNW.

    - **Tanulói nyilvántartás**
        - Az intézményi adminisztrációs rendszerek alapvető funkciója az adatok biztonságos és strukturált tárolása.

        - **Személyes és jogviszony adatok:** A diákok, szülők elérhetőségei, születési adatok, sajátos nevelési igény (SNI) vagy beilleszkedési, tanulási, magatartási nehézség (BTMN) rögzítése.
        - **Statisztikai adatszolgáltatás:** A rendszerek képesek automatikusan adatot szolgáltatni a fenntartó és a minisztérium felé (KIR - Köznevelési Információs Rendszer).
        - **Iratkezelés:** Bizonyítványok, törzslapok, igazolások nyomtatásának és nyilvántartásának előkészítése.

- **Elektronikus napló (E-napló)**
    - A hagyományos papíralapú naplót váltotta fel, funkciói lényegesen szélesebb körűek:

    - **Értékelés rögzítése:** Az érdemjegyek, szöveges értékelések azonnali adminisztrációja, amelyből a rendszer automatikusan átlagot számol.
    - **Mulasztások vezetése:** A hiányzások (igazolt és igazolatlan), késések pontos vezetése percalapon.
    - **Tananyag adminisztrációja:** Az órák témájának, a házi feladatoknak a rögzítése, ami a hiányzó diákok számára is nyomon követhetővé teszi a haladást.
    - **Kommunikációs csatorna (e-Ügyintézés):** Az e-naplók modulfunkciója lehetővé teszi a hivatalos, GDPR-konform kommunikációt a szülők, a diákok és a pedagógusok között (pl. üzenetküldés, fogadóóra foglalás, igazolások feltöltése).
    - **Transzparencia:** A szülők mobilapplikáción vagy böngészőn keresztül valós időben értesülnek gyermekük előmeneteléről.


## A5. tétel: Szövegszerkesztés és bemutatókészítés

Forrás: ChatGPT

> A digitális dokumentumkészítés alapvető informatikai kompetencia. A szövegszerkesztés célja strukturált, jól formázott dokumentumok létrehozása, míg a bemutatókészítés célja az információk vizuális és hatékony átadása. A modern eszközök között megtalálhatók a klasszikus WYSIWYG („What You See Is What You Get”) szerkesztők, a jelölőnyelveken alapuló rendszerek és a webes együttműködést támogató platformok.

- **Szövegszerkesztés**
    - Olyan alkalmazás, amely dokumentumok létrehozását, módosítását és formázását teszi lehetővé.
    - Példák:
        - [Microsoft Word](https://www.microsoft.com/microsoft-365/word)
        - [LibreOffice Writer](https://www.libreoffice.org/discover/writer/)
        - [Google Dokumentumok](https://docs.google.com)
        - [OnlyOffice Docs](https://www.onlyoffice.com/docs.aspx)

    - **WYSIWYG elv**
        - What You See Is What You Get
        - A szerkesztőben látott megjelenés közel megegyezik a nyomtatott vagy exportált dokumentummal.
        - Előnye: könnyű használat.
        - Hátránya: nagy dokumentumoknál nehezebb automatizálni.

    - Karakter-, bekezdés- és oldalformázás
        - Karakterformázás
            - Betűtípus (font)
            - Betűméret
            - Félkövér, dőlt, aláhúzott, áthúzott
            - Szín, kiemelés
            - Felső és alsó index
            - Kiskapitális

        - Bekezdésformázás
            - Igazítás
            - Behúzások
            - Sortávolság
            - Térközök

        - Oldalformázás
            - Margók
            - Oldalméret (A4, A3 stb.)
            - Fejléc és lábléc
            - Oldalszámozás
            - Hasábok
            - Tájolás

    - Stílusok és sablonok
        - **Stílus**
            - Előredefiniált formázási beállítások összessége.
            - Biztosítja az egységes megjelenést.
            - Példák: Címsor 1, Címsor 2, Normál szöveg, Idézet

            - Előnyök:
                - gyors módosíthatóság
                - automatikus tartalomjegyzék
                - konzisztens formázás

        - **Sablon (Template)**
            - Előre elkészített dokumentumváz.
            - Tartalmazhat: stílusokat, fejlécet, láblécet logókat, oldalszámozást


    - Objektumok beszúrása
        - Képek
        - Táblázatok
        - Diagramok
        - Hivatkozások
        - Képletek
        - SmartArt és folyamatábrák

    - Hivatkozások és automatikus elemek
        - Tartalomjegyzék
        - Ábrajegyzék
        - Irodalomjegyzék
        - Kereszthivatkozások
        - Lábjegyzetek
        - Végjegyzetek


    - Dokumentumformátumok
        - DOCX: MSOffice alapértelmezett
        - ODT: OpenDocument szabvány
        - PDF: platformfüggetlen hordozható dokumentum formátum
            - Előnyei:
                - Platformfüggetlen
                - Nehezen módosítható
                - Nyomdai célokra alkalmas
                - Betűkészletek beágyazhatók
        - RTF: Rich Tect, egyszerű formázott szöveg
        - TXT: formázatlan szöveg
        - Markdown: Egyszerű jelölőnyelv
            - Előnyei:
                - Ember által jól olvasható
                - Könnyen verziókezelhető
                - Könnyen konvertálható
            - Dokumentáció (MKDocs), jegyzetek, weboldalak, prezentációk (Marp, Sli.dev)
        - Latex: Tudományos dokumentumkészítés
            - Előnyei: 
                - Kiváló tipográfia
                - Matematikai képletek támogatása
                - Automatizált számozás
                - Hivatkozáskezelés
                - Bibliográfia-kezelés (BibTeX)
            - Hátrányok:
                - Meredekebb tanulási görbe
                - Fordítás szükséges
            - tudományos publikációk, szakdolgozatok, könyvek, matematikai dokumentumok

- Bemutatókészítés
    - A jó prezentáció jellemzői
        - Rövid szöveg
        - Nagyméretű betűk
        - Jól olvasható színek
        - Sok vizuális elem
        - Kevés információ diánként
        - 6×6 szabály
            - Legfeljebb 6 sor
            - Soronként legfeljebb 6 szó
            - (Nem kötelező szabály, inkább ajánlás.)

    - Prezentációs szoftverek

        - [Microsoft PowerPoint](https://www.microsoft.com/microsoft-365/powerpoint)

            - Legelterjedtebb prezentációs rendszer
            - PPTX formátum
            - Animációk
            - Áttűnések
            - Előadói nézet

        - [LibreOffice Impress](https://www.libreoffice.org/discover/impress/)
            - Nyílt forráskódú
            - PPTX kompatibilitás
            - Ingyenes

        - [Google Diák](https://slides.google.com?utm_source=chatgpt.com)
            - Webes működés
            - Valós idejű együttműködés
            - Felhőalapú tárolás

        - [Canva](https://www.canva.com?utm_source=chatgpt.com)
            - Webes grafikai és prezentációs platform
            - Sablonalapú működés
            - Drag-and-drop szerkesztés
            - Lehetőségek:
                - prezentáció
                - plakát
                - infografika
                - közösségi média tartalom
                - videó
            - Előnyök
                - Rendkívül egyszerű használat
                - Modern sablonok
                - Együttműködés támogatása
                - AI-alapú funkciók
            - Hátrányok
                - Korlátozott testreszabhatóság
                - Internetkapcsolat szükséges

        - [Prezi](https://prezi.com?utm_source=chatgpt.com)
            - Nem lineáris prezentációs rendszer
            - Nagy vászon (canvas) használata
            - Zoomolható struktúra
            - Előnyök:
                - Látványos
                - Összefüggések bemutatására kiváló
            - Hátrányok:
                - Könnyű túlzásba vinni az animációkat
                - Egyes hallgatóknak zavaró lehet

        - Beamer
            - LaTeX prezentációs osztálya
            - Előnyök
                - Tudományos előadásokhoz ideális
                - Kiváló képletkezelés
                - Verziókezelhető
                - Automatizálható
            - Hátrányok
                - Programozásszerű szerkesztés
                - Lassabb elkészítés

        - Sli.dev
            - Markdown alapú prezentációs rendszer
            - Webes technológiákra épül (Vue.js)
            - Fejlesztők körében népszerű
            - Előnyök
                - Git kompatibilis
                - Markdown alapú
                - Programozható
                - Interaktív elemek

            - Kimenetek
                - PDF
                - Weboldal
                - Prezentációs mód

## A6. tétel: Digitális képek és videófelvételek készítése, hangok rögzítése. Pixelgrafikai alapfogalmak (színmélység, színábrázolás, felbontás, fájlformátumok), képszerkesztő programok és műveletek. Vektorgrafika, szerkesztőprogramok, alapvető alakzatok, műveletek. Videókészítés, digitális és optikai zoom, képkockaszám, szerkesztőprogramok, műveletek.

- **Digitális képek, videók készítése és hangok rögzítése**
    - A fizikai környezetből érkező analóg jelek (pl. fény, hang) számítógépes feldolgozásra alkalmassá tétele mintavételezéssel és kvantálással történik.
    - **Hangrögzítés**: A mikrofon a hanghullámokat alakítja át elektromos jelsorozattá. 
    - **Képrögzítés**: Fényképezőgép, szkenner, okostelefon vagy orvosi képalkotók (MR, CT) segítségével a látható (vagy azon túli) elektromágneses hullámok alakulnak digitális adatokká.
    - **A digitális fényképezés alapparaméterei** (az „expozíciós háromszög”):
        - **Záridő (Shutter)**: A kép elkészítéséhez (az expozícióhoz) felhasznált idő.
        - **ISO**: Az eszköz (fényképezőgép szenzorának) fényérzékenységét meghatározó paraméter.
        - **Apertúra (Rekesz)**: A lencséken keresztül a szenzorra jutó fénymennyiség fizikai szabályozása.

- **Digitális és optikai zoom**
    - **Optikai zoom**: Az objektív lencserendszerének mozgatásával, a gyújtótávolság fizikai módosításával jön létre, így használatakor nem lép fel minőségromlás. Hátránya, hogy nehezítheti a kép elkészítését (pl. könnyebb bemozdulni).
    - **Digitális zoom**: A képet szoftveresen, digitális átméretezéssel nagyítja a gép, ami szükségszerűen a képminőség romlásával jár.

- **Pixelgrafikai alapfogalmak (Színábrázolás, Színmélység, Felbontás)**
    - A **pixelgrafikus ábrázolás** során a képet egy rács mentén, mátrixba rendezett képpontok (pixelek) alkotják.
    - **Felbontás**: A képet alkotó sorok és oszlopok száma (pl. 720p HD: 1280x720, 1080p Full HD: 1920x1080, 4K: 3840x2160). A kitüntetett oldalarányok jellemzően 4:3 vagy 16:9.
    - **Színterek és színábrázolás**:
        - *RGB*: Vörös, zöld és kék komponensekből keveri ki a színeket (pl. a BMP formátum jellemzője).
        - *HSL / HSV színtér*: A színeket a Hue (színárnyalat), Saturation (telítettség), és Lightness/Value (fényesség vagy feketétől mért színérték) alapján írja le.
        - *YCbCr színtér*: Az Y a fényességet (luminancia), a Cb és Cr értékek pedig a színinformációt (chroma) tárolják.

- **Tömörítés (CoDec) és Képformátumok**
    - A fájlméret csökkentése érdekében kódoló/dekódoló (CoDec) algoritmusokat használunk, melyek lehetnek veszteségesek vagy veszteségmentesek.
    - **BMP**: Tömörítetlen, tipikusan 24 bites (RGB) formátum. Fájlmérete kifejezetten nagy.
    - **JPEG**: A legnépszerűbb formátum, amely DCT (Diszkrét Koszinusz Transzformáció) alapú, jellemzően veszteséges tömörítést használ. Természetes fotókhoz ideális, de éles kontúroknál hibák (blokkosodás) léphetnek fel.
    - **PNG**: Veszteségmentes, támogatja az átlátszóságot (alpha csatorna). Ideális szövegek, logók, éles vonalak tárolására.
    - **PSD és XCF**: Az Adobe Photoshop és a GIMP saját projektfájljai, melyek a rétegeket, maszkokat és effekteket is megőrzik a későbbi szerkesztéshez.

- **Képszerkesztő programok és pixelgrafikus műveletek**
    - Programok: Egyszerűbb (Paint, Paint.NET, PhotoScape), haladó (GIMP - ingyenes, Adobe Photoshop - professzionális), és online (Pixlr, Photopea) alkalmazások.
    - **Alapműveletek és korrekciók**:
        - Intenzitás és fényerő beállítás: Fényesség, kontraszt, árnyékok, szintek (Levels) és görbék (Curves) módosítása.
        - Színkorrekció: Színhőmérséklet (Color temperature), színegyensúly, telítettség változtatása.
    - **Kijelölés és Transzformációk**: Lasszó, varázspálca a terület kiválasztására; skálázás, forgatás, tükrözés, perspektíva torzítása.
    - **Rétegkezelés (Layers)**: Képelemek egymásra helyezése, rétegsorrend, átlátszóság (Opacity), maszkok és keverési módok (Blending modes) használata.
    - **Retusálás**: Klónozás, vörösszem-effektus eltávolítása, hibák eltüntetése (healing), tartalomalapú kitöltés (Photoshop).

```mermaid
flowchart LR
    A[Képi ábrázolás módjai]
    A --> B[Pixelgrafika]
    A --> C[Vektorgrafika]
    B --> D[Pixelek mátrixa<br/>(Felbontásfüggő)]
    C --> E[Matematikai képletek<br/>(Veszteségmentesen nagyítható)]
    D --> F[Népszerű formátumok:<br/>JPEG, PNG, BMP]
    E --> G[Népszerű formátumok:<br/>SVG, EPS, AI]
```

- **Vektorgrafika, programok és műveletek**
    - A vektorgrafika nem pixelekből, hanem kétdimenziós matematikai alakzatokból és útvonalakból épül fel, így minőségromlás nélkül tetszőlegesen nagyítható.
    - Alapformátuma az **SVG**, amely XML-szerű szintaxissal írja le a képet (így akár szövegesen is tömöríthető).
    - Szoftverek: InkScape, Pen Tool SVG, Vectr.
    - **Alapvető alakzatok**: Kör, ellipszis, téglalap (kerekíthető sarkokkal), csillag, sokszög, körív, szöveg, és szabadkézi vonalak (szabadkézi eszközök, Pen tool).
    - **Műveletek**:
        - Kitöltés (Fill) és körvonal (Stroke) szerkesztése, színátmenetek (Gradiens) alkalmazása.
        - Több alakzat kezelése: igazítás (Align) és elosztás (Distribute), objektumok csoportosítása és felbontása (Group/Ungroup), rétegsorrend beállítása (előre/hátra küldés).
        - **Vektorizálás (Trace bitmap)**: Egy pixelgrafikus (raszteres) kép automatikus matematikai alakzatokká alakítása.

- **Audio rögzítés és formátumok**
    - Hangformátumok: WAV (tömörítetlen, RIFF WAVE), AIFF (Apple tömörítetlen PCM), MP3.
    - Jellemzők: Mintavételi frekvencia (pl. 44100 Hz, 48000 Hz), felbontás (8, 16 bit), csatornák száma (mono, stereo).
    - Szerkesztő: Pl. az **Audacity**, ahol a hangot hullámforma formájában láthatjuk és manipulálhatjuk.

- **Videókészítés, képkockaszám, formátumok és szerkesztés**
    - **Képkockaszám (FPS - Frame Per Second)**: A másodpercenként rögzített/megjelenített képkockák száma (pl. filmeknél 24, videórögzítőknél 30 vagy 60).
    - Formátumok (Konténerek): MP4 (modern streaming, audio+video+felirat), AVI (Audio Video Interleave), MKV (flexibilis, platformfüggetlen).
    - **Szerkesztőprogramok**: Davinci Resolve (professzionális, ingyenes), Filmora, OpenShot, Camtasia, OBS (képernyőfelvételhez).
    - **Videószerkesztési műveletek**:
        - Vágás (Editing), képkockák egymás után fűzése.
        - Hangok keverése (Audio mixing).
        - Színkezelés (Color management) és speciális effektek (VFX) hozzáadása.
        - Renderelés és Exportálás (tartalom újrakódolása a megfelelő CoDec-kel és felbontással a megosztáshoz).

## A7. tétel: Táblázatkezelés: adattípusok, képletek, hivatkozások, függvények, diagramok, táblázatkezelő programok szolgáltatásai.

Forrás: ChatGPT

> A táblázatkezelés célja adatok strukturált tárolása, feldolgozása, elemzése és megjelenítése. A táblázatkezelő programok lehetővé teszik matematikai és statisztikai számítások elvégzését, valamint az eredmények grafikus megjelenítését. A modern irodai és üzleti környezet egyik legfontosabb eszközei.

- **Táblázatkezelő programok**
    - Olyan alkalmazások, amelyek sorokból és oszlopokból álló munkalapokon tárolják az adatokat.
    - Példák:
        - Microsoft Excel
        - LibreOffice Calc
        - Google Táblázatok
        - OnlyOffice Spreadsheet
        - Apple Numbers

    - Alapfogalmak:
        - Munkafüzet (Workbook)
        - Munkalap (Worksheet)
        - Sor (Row)
        - Oszlop (Column)
        - Cella (Cell)
        - Cellatartomány (Range)

- **Adattípusok**
    - Szám
        - Egész
        - Tört
        - Negatív szám
    - Szöveg
    - Dátum
    - Idő
    - Logikai érték
        - IGAZ (TRUE)
        - HAMIS (FALSE)
    - Képlet eredménye

    - Megjelenítési formátumok:
        - Pénznem
        - Százalék
        - Dátum
        - Idő
        - Tudományos alak
        - Egyedi formátumok

- **Képletek**
    - A képletek mindig "=" jellel kezdődnek.
    - Céljuk számítások végrehajtása a cellák tartalmán.

    - Alapműveletek:
        - Összeadás (+)
        - Kivonás (-)
        - Szorzás (*)
        - Osztás (/)
        - Hatványozás (^)

    - Műveleti sorrend:
        - Zárójel
        - Hatványozás
        - Szorzás, osztás
        - Összeadás, kivonás

- **Hivatkozások**
    - Relatív hivatkozás
        - Másoláskor módosul.
        - Példa: =A1+B1
    - Abszolút hivatkozás
        - Másoláskor nem változik.
        - "$" jellel jelöljük.
        - Példa: =$A$1
    - Vegyes hivatkozás
        - Példa: =$A1
    - Munkalapok közötti hivatkozás
        - Példa: =Munkalap2!A1

- **Függvények**
    - Előre elkészített képletek.
    - Szintaxis: =FÜGGVÉNY(név;paraméterek)
    - Matematikai függvények:
        - SZUM()
        - SZORZAT()
        - KEREKÍT()
    - Statisztikai függvények:
        - ÁTLAG()
        - DARAB()
        - DARAB2()
        - MAX()
        - MIN()

    - Logikai függvények:
        - HA()
        - ÉS()
        - VAGY()
        - NEM()
    - Kereső függvények:
        - FKERES()
        - XKERES()
        - INDEX()
        - HOL.VAN()
    - Dátumkezelő függvények:
        - MA()
        - MOST()
        - ÉV()
        - HÓNAP()
        - NAP()
- **Diagramok**
    - A numerikus adatok grafikus megjelenítésére szolgálnak.
    - Segítségükkel könnyebben felismerhetők az összefüggések és trendek.
    - Diagram részei:
        - Diagramcím
        - Tengelyek
        - Jelmagyarázat
        - Adatsorok
        - Adatpontok
```mermaid
flowchart LR
    A[Adatok] --> B[Diagram]
    B --> C[Oszlopdiagram]
    B --> D[Vonaldiagram]
    B --> E[Kördiagram]
    B --> F[Pontdiagram]
```
- **Adatrendezés és szűrés**
    - Rendezés:
        - Növekvő
        - Csökkenő
        - Többszintű rendezés
    - Szűrés:
        - Automatikus szűrő
        - Egyéni feltételek
        - Szöveges szűrés
        - Szám szerinti szűrés
        - Dátumszűrés

- **Feltételes formázás**

    - A cellák automatikus formázása feltételek alapján.
    - Példák:
        - Piros háttér 50 pont alatt
        - Zöld háttér 90 pont felett
        - Adatsávok
        - Színskálák
        - Ikonkészletek

- **Adatérvényesítés**

    - Hibás adatok bevitelének megakadályozása.

    - Példák:
        - Csak egész szám engedélyezett
        - Minimum és maximum érték megadása
        - Legördülő lista használata
        - Dátumtartomány korlátozása

- **Kimutatások (Pivot tábla)**

    - Nagy adathalmazok gyors összesítésére szolgál.
    - Segítségével:
        - csoportosíthatunk
        - összegezhetünk
        - átlagolhatunk
        - statisztikákat készíthetünk


- **Makrók és automatizálás**
    - Ismétlődő feladatok automatizálása.
    - Excel esetén VBA (Visual Basic for Applications).
    - LibreOffice esetén LibreOffice Basic.

    - Felhasználás:
        - Riportok készítése
        - Adattisztítás
        - Importálás/exportálás

- **Táblázatkezelő programok szolgáltatásai**
    - Számítások végzése
    - Diagramkészítés
    - Adatimport és export
    - Statisztikai elemzés
    - Szűrés és rendezés
    - Feltételes formázás
    - Pivot táblák
    - Együttműködés (Google Sheets)
    - Makrók és automatizálás
    - Adatkapcsolatok külső rendszerekhez

- **Tipikus felhasználási területek**
    - Költségvetések
    - Nyilvántartások
    - Statisztikai elemzések
    - Oktatási eredmények feldolgozása
    - Tudományos mérések kiértékelése
    - Vállalati riportok
    - Projekttervezés

## A8. tétel: Közérdekű adatbázisok elérése, adatok lekérdezése, szűrési feltételek megadása. Adatbáziskezelés alapfogalmai, rekord, mező, kulcs fogalma. A relációs adatbázis-kezelés elve. Normalizáció. Az SQL nyelv elemei. Sémák létrehozása, módosítása és törlése. Rekord felvétele, módosítása és törlése. Egyszerű lekérdezések és alkérdések.

Forrás: SZTE Adatbázisok gyakorlat jegyzet + SQL jegyzetek https://www.inf.u-szeged.hu/~gnemeth/kurzusok/adatbgyak/exe/AdatbazisokGyakorlat2020/

> Az adatbázis olyan strukturált adathalmaz, amely lehetővé teszi nagy mennyiségű adat hatékony tárolását, kezelését és visszakeresését. Az adatbázis-kezelő rendszerek (DBMS) biztosítják az adatok konzisztens tárolását, a többfelhasználós hozzáférést és a lekérdezések végrehajtását.

- **Közérdekű adatbázisok elérése**
    - Nyilvánosan hozzáférhető adatbázisok:
        - KSH statisztikai adatbázis
        - KIR (Köznevelési Információs Rendszer)
        - Magyar Közlöny
        - Céginformációs rendszerek
        - Nyílt adatkatalógusok (Open Data)
        - Könyvtári és tudományos adatbázisok
    - Elérési módok:
        - Webes felület
        - API
        - SQL alapú lekérdezés
        - Exportált állományok (CSV, XML, JSON)

- **Adatok lekérdezése és szűrése**
    - A lekérdezés célja az adatbázisban található információk visszakeresése.
    - A szűrés feltételekkel történik.

```sql
SELECT *
FROM Hallgato
WHERE szak = 'Programtervező informatikus';
```

- Gyakori szűrőfeltételek:
    - Összehasonlítás:
        - `=`
        - `<>`
        - `<`
        - `>`
        - `<=`
        - `>=`
    - Logikai operátorok:
        - `AND`
        - `OR`
        - `NOT`
    - Tartomány:
        - `BETWEEN`
    - Halmaz:
        - `IN`
    - Mintaillesztés:
        - `LIKE`
            - `%` tetszőleges karaktersorozat
            - `_` egyetlen karakter
    - Hiányzó érték:
        - `IS NULL`

```sql
SELECT nev
FROM Hallgato
WHERE atlag >= 4.5
  AND evfolyam = 3;
```

- **Adatbáziskezelés alapfogalmai**
    - **Adat**
        - Valamilyen tény vagy információ reprezentációja.
    - **Adatbázis**
        - Összetartozó adatok szervezett gyűjteménye.
    - **Tábla (Relation)**
        - Azonos szerkezetű adatok gyűjteménye.
    - **Rekord (Tuple, Sor)**
        - Egy objektumhoz tartozó adatok összessége.

| Neptun | Név | Átlag |
|---------|---------|---------|
| ABC123 | Kovács Anna | 4.7 |

- **Mező (Attribútum, Oszlop)**
    - A rekord egy tulajdonsága.

| Neptun | Név | Átlag |
|---------|---------|---------|

- **Kulcs fogalma**
    - A rekordok egyedi azonosítására szolgál.

    - **Elsődleges kulcs (Primary Key)**
        - Egyedileg azonosítja a rekordot.
        - Nem lehet NULL.
        - Nem ismétlődhet.

    - **Idegen kulcs (Foreign Key)**
        - Másik tábla elsődleges kulcsára hivatkozik.
        - Kapcsolatot hoz létre a táblák között.

```mermaid
erDiagram
    HALLGATO {
        string neptun PK
        string nev
    }

    TARGY {
        int targy_id PK
        string nev
    }

    FELVESZ {
        string neptun FK
        int targy_id FK
    }

    HALLGATO ||--o{ FELVESZ : felveszi
    TARGY ||--o{ FELVESZ : szerepel
```

- **A relációs adatbázis-kezelés elve**
    - Az adatokat táblákban tároljuk.
    - A táblák kulcsokon keresztül kapcsolódnak.
    - Matematikai alapja a relációs algebra.
    - Fő célok:
        - Adatredundancia csökkentése
        - Konzisztencia biztosítása
        - Adatintegritás fenntartása
        - Hatékony lekérdezhetőség

- **Kapcsolattípusok**
    - Egy-egy (1:1)
    - Egy-több (1:N)
    - Több-több (N:M)

```mermaid
flowchart LR
    A[Oktató]
    B[Tárgy]

    A -- 1:N --> B
```

- **Normalizáció**
    - Az adatbázis-tervezés során alkalmazott eljárás.
    - Célja:
        - redundancia csökkentése
        - anomáliák megszüntetése
        - adatintegritás javítása

- **1. normálforma (1NF)**
    - Minden mező atomi értéket tartalmaz.
    - Nincsenek többszörös vagy összetett attribútumok.

| Hallgató | Telefonszám |
|-----------|------------|
| Kovács | 123456 |

Nem:

| Hallgató | Telefonszámok |
|-----------|------------|
| Kovács | 123456, 654321 |

- **2. normálforma (2NF)**
    - 1NF teljesül.
    - Minden nem kulcs attribútum teljes mértékben függ a kulcstól.

- **3. normálforma (3NF)**
    - 2NF teljesül.
    - Nincs tranzitív függőség.

Példa:

| Irányítószám | Település |
|--------------|-----------|

külön táblába kerül a hallgatóktól.

- **SQL (Structured Query Language)**
    - Relációs adatbázisok szabványos nyelve.
    - Részei:
        - DDL (Data Definition Language)
        - DML (Data Manipulation Language)
        - DQL (Data Query Language)
        - DCL (Data Control Language)

- **DDL – Adatdefiníciós utasítások**
    - Adatbázis objektumok létrehozása és módosítása.

| Parancs | Funkció |
|----------|----------|
| CREATE | Létrehozás |
| ALTER | Módosítás |
| DROP | Törlés |

- Tábla létrehozása

```sql
CREATE TABLE Hallgato (
    neptun CHAR(6) PRIMARY KEY,
    nev VARCHAR(100),
    atlag DECIMAL(3,2)
);
```

- Tábla módosítása

```sql
ALTER TABLE Hallgato
ADD email VARCHAR(100);
```

- Tábla törlése

```sql
DROP TABLE Hallgato;
```

- **DML – Adatmódosító utasítások**
    - Rekordok kezelése.

- Rekord felvétele

```sql
INSERT INTO Hallgato
VALUES ('ABC123', 'Kovács Anna', 4.70);
```

- Rekord módosítása

```sql
UPDATE Hallgato
SET atlag = 4.90
WHERE neptun = 'ABC123';
```

- Rekord törlése

```sql
DELETE FROM Hallgato
WHERE neptun = 'ABC123';
```

- **Egyszerű lekérdezések**

- Minden rekord lekérdezése

```sql
SELECT *
FROM Hallgato;
```

- Meghatározott oszlopok

```sql
SELECT nev, atlag
FROM Hallgato;
```

- Rendezés

```sql
SELECT *
FROM Hallgato
ORDER BY atlag DESC;
```

- Csoportosítás

```sql
SELECT szak,
       AVG(atlag)
FROM Hallgato
GROUP BY szak;
```

- **Összesítő függvények**

| Függvény | Jelentés |
|-----------|-----------|
| COUNT() | Darabszám |
| SUM() | Összeg |
| AVG() | Átlag |
| MIN() | Minimum |
| MAX() | Maximum |

```sql
SELECT COUNT(*)
FROM Hallgato;
```

- **Táblák összekapcsolása (JOIN)**

```sql
SELECT h.nev,
       t.nev
FROM Hallgato h
JOIN Felvesz f
    ON h.neptun = f.neptun
JOIN Targy t
    ON f.targy_id = t.targy_id;
```

- **Alkérdezések (Subquery)**
    - Olyan lekérdezés, amely egy másik lekérdezés részeként fut le.

- Egyértékű alkérdezés

```sql
SELECT nev
FROM Hallgato
WHERE atlag >
(
    SELECT AVG(atlag)
    FROM Hallgato
);
```

A fenti lekérdezés az átlag feletti tanulmányi eredményű hallgatókat adja vissza.

- Halmazt visszaadó alkérdezés

```sql
SELECT nev
FROM Hallgato
WHERE neptun IN
(
    SELECT neptun
    FROM Felvesz
    WHERE targy_id = 10
);
```

- **SQL nyelv fő végrehajtási sorrendje**

```text
FROM
WHERE
GROUP BY
HAVING
SELECT
ORDER BY
```

- **Adatbázis-tervezési alapelvek**
    - Egy adat csak egy helyen szerepeljen.
    - Minden táblának legyen elsődleges kulcsa.
    - Az idegen kulcsok biztosítsák a kapcsolatok integritását.
    - Törekedni kell legalább 3NF normalizációra.
    - Az adattípusokat körültekintően kell megválasztani.
    - A gyakori keresési feltételekre indexeket célszerű létrehozni.

> Az adatbázis-kezelés célja az adatok strukturált, konzisztens és hatékony tárolása. A relációs adatbázisok a táblák, kulcsok és kapcsolatok segítségével biztosítják az adatok integritását, míg az SQL nyelv lehetőséget ad az adatok létrehozására, módosítására, törlésére és lekérdezésére.

## A9. tétel: Programozási tételek a köznevelésben, kiválasztás, kiválogatás, lineáris és logaritmikus keresés, rendezési algoritmusok (beszúró - és buborékrendezés, kupacrendezés, gyorsrende-zés), problémamegoldási módszerek, eljárások, függvények és rekurzió a köznevelésben, rekurzióval megoldható problémák és klasszikus példák (hanoi torony probléma, euklideszi algoritmus). 

Forrás: NotebookLM, tankönyvek, AlgaI-II jegyzet (BSc)

- **Programozási tételek a köznevelésben (Kiválasztás, kiválogatás)**
    - A köznevelési tankönyvek alapján a programozási tételek (típusalgoritmusok) a mindennapi problémák algoritmizálására szolgálnak.
    - **Kiválasztás (és maximum/minimumkiválasztás)**: Tudjuk, hogy egy sorozatban van egy keresett tulajdonságú (vagy legnagyobb/legkisebb) elem, és ennek az értékét vagy pozícióját keressük.
    - **Kiválogatás (Szűrés)**: A szükséges és szükségtelen adatok szétválasztását jelenti. A digitális világban (például adatbázisoknál) a szűrők segítségével csak a feltételeknek megfelelő elemeket tartjuk meg és jelenítjük meg egy listában.
    - A **keresés algoritmusa** lényegében az eldöntés (van-e ilyen elem?) és a kiválasztás (melyik az?) tételeinek egybeépítése.

- **Keresési algoritmusok**
    - **Lineáris keresés**: Egy adott (akár rendezetlen) tömbben keresünk egy elemet. A sorozat elemeit sorban megvizsgáljuk, és ha megtaláltuk, visszaadjuk az indexét. Futási ideje (ordója) $O(n)$.
    - **Logaritmikus (Bináris) keresés**: Az "oszd meg és uralkodj" elv alapján működik, és kizárólag rendezett sorozaton alkalmazható. A sorozatot középen kettéosztjuk (felosztás), majd rekurzívan csak abban a félben folytatjuk a keresést, ahol a keresett kulcs lehet (uralkodás). A felezések miatt az időigénye logaritmikus, $O(\log n)$.

- **Rendezési algoritmusok**
    - **Beszúró rendezés (Insertion sort)**: Úgy működik, ahogy az ember a kezében lévő kártyalapokat rendezi. Egy lapot felveszünk, és a már rendezett részben jobbról balra haladva a megfelelő helyre szúrjuk be. Futási ideje legrosszabb esetben $O(n^2)$.
    - **Buborékrendezés (Bubble sort)**:  A szomszédos elemek ismételt összehasonlításán és cseréjén alapul, futásideje $O(n^2)$.
    - **Kupacrendezés (Heap sort)**: A prioritási soroknál is használt kupac (heap) adatszerkezetre épül, amely egy majdnem teljes bináris fa, ahol a maximális elem mindig a gyökérben van. A rendezés során ezt a maximumot vesszük ki, majd helyreállítjuk a kupactulajdonságot. Helyben rendező algoritmus, futásideje stabilan $O(n \log n)$.
    - **Gyorsrendezés (Quick sort)**: Oszd meg és uralkodj elvű algoritmus. Egy felosztó eljárással (partition) választ egy vezérelemet (pivot), és a tömböt úgy rendezi át, hogy az egyik felébe a pivotnál kisebbek, a másikba a nagyobbak kerüljenek. Ezt követően a két részt rekurzívan rendezi. Legjobb és átlagos esetben $O(n \log n)$, de legrosszabb esetben (ha a felosztás nagyon kiegyensúlyozatlan, pl. már rendezett tömb esetén) $O(n^2)$ futásidejű.

- **Problémamegoldási módszerek**
    - **Oszd meg és uralkodj**: Három fázisból áll: 
        1. *Felosztás*: A feladatot diszjunkt, kisebb méretű részfeladatokra bontjuk.
        2. *Uralkodás*: A részfeladatokat rekurzív módon megoldjuk (vagy ha elég kicsik, közvetlenül).
        3. *Összevonás*: A részmegoldásokból előállítjuk az eredeti feladat megoldását.
    - **Dinamikus programozás**: A rekurzió során gyakran előfordul, hogy ugyanazokat a részproblémákat többször is kiszámoljuk. Ennek elkerülésére a már kiszámolt részmegoldásokat eltároljuk és újra felhasználjuk. Ez történhet iteratívan (táblázatkitöltéssel, bottom-up) vagy rekurzívan, memorizálással (feljegyzéses módszer, top-down).

- **Eljárások és függvények a köznevelésben**
    - Az alprogramok célja, hogy elkerüljük a kód ismétlését (ha valamit többször kell végrehajtani), és olvashatóbbá tegyük a főprogramot.
    - **Függvény**: Olyan alprogram, amely a futása végén egy konkrét értékkel (visszatérési értékkel) tér vissza a hívás helyére (ezt a `return` szóval adjuk meg).
    - **Eljárás**: Abban különbözik a függvénytől, hogy tevékenységet hajt végre, de nincs visszatérési értéke. A Python és sok más modern nyelv nem tesz éles különbséget, az eljárásokat egyszerűen visszatérési érték nélküli függvényként kezelik.

- **Rekurzió a köznevelésben**
    - A rekurzió egy olyan művelet, amely végrehajtáskor önmagát ismétli, a saját maga által definiált műveletet hajtja végre egy kisebb problémára.
    - Két fő része van:
        1. **Alapeset (kilépési feltétel)**: A probléma azon esete, amit már előre tudunk és könnyen kiszámítható (nincs újabb hívás).
        2. **Rekurzív eset**: A problémát önmaga kisebb példányainak meghívásával oldjuk meg.
    - *Végtelen rekurzió*: Ha hiányzik vagy hibás a kilépési feltétel, a program végtelen ciklusba esik, ami `StackOverflowError`-t (veremtúlcsordulást) okozhat.

- **Rekurzióval megoldható problémák és klasszikus példák**
    - **Hanoi tornyai probléma**: Adott 3 rúd, az elsőn $n$ korong. A korongokat az elsőről az utolsó rúdra kell átmozgatni úgy, hogy egyszerre csak egyet léphetünk, és nagyobb korong nem kerülhet kisebbre. Ennek megoldása jellegzetesen rekurzív.
    - **Útvonalkeresés sakktáblán/rácson**: Annak kiszámítása, hányféleképpen juthatunk el az $n \times k$ méretű tábla bal felső sarkából a jobb alsóba (csak jobbra és lefelé lépve). Megoldása: `utak(k-1, n) + utak(k, n-1)`.
    - **Faktoriális számítás**: $n! = n \times (n-1)!$.
    - **Euklideszi algoritmus**: Két szám legnagyobb közös osztójának megkeresése, rekurzív megfogalmazásban: $LNKO(a,b) = LNKO(b, a \mod b)$, ahol az alapeset $b=0$, ekkor a megoldás $a$.

## A10. tétel: Adatstruktúrák alkalmazása a modellezésben (lánc, fa, gráf), klasszikus absztrakt adatszerkezetek: verem, sor, prioritási sor. Verem, sor és prioritási sor megvalósítása. Fa és gráf bejárások (szélességi és mélységi bejárás, mélységi keresés és alkalmazásai: topologikus rendezés, erősen összefüggő komponensek). 

- **Adatstruktúrák alkalmazása a modellezésben**
    *   Az **adatszerkezet** az adatok tárolására és szervezésére szolgáló módszer (konstrukció), amely lehetővé teszi az adatokhoz való hatékony hozzáférést és azok módosítását.
    *   A megfelelő absztrakt adatszerkezet megválasztása az algoritmus fontos építőeleme, és a konkrét megvalósítás (implementáció) a kulcs az optimális futásidőhöz.
    *   **Lánc (Lista)**: Az adatok lineáris sorrendben követik egymást.
        *   Megvalósítható folytonos memóriaterületen (közvetlen elérésű tömb), ahol az indexek elérése $O(1)$ idejű, de a méret változtatása drága.
        *   Megvalósítható **láncolt listaként**, ahol minden kulcs mellé mutatókat tárolunk a következő (és kétszeresen láncolt lista esetén a megelőző) elemre.
    *   **Fa**: Összefüggő, körmentes gráf, amelynek bármely két csúcsát pontosan egy út köti össze. A modellezésben hierarchikus viszonyok leírására használjuk (pl. gyökeres fák, ahol van egy kitüntetett csúcs).
    *   **Gráf**: Olyan adatszerkezet, amellyel csúcsokat (objektumokat) és a köztük lévő kapcsolatokat (éleket) modellezhetjük. Irányított és irányítatlan formában is használatos.

- **Klasszikus absztrakt adatszerkezetek: Verem, Sor, Prioritási sor**
    *   **Verem (Stack)**: Olyan adatszerkezet, ahol a beszúrás és a törlés csak egy meghatározott pozícióban (a verem tetején) történhet.
        *   **LIFO (Last-In, First-Out)** elv alapján működik: mindig a legutoljára beszúrt elemet vehetjük ki először.
        *   Alkalmazása: például egy szó megfordítása, visszavonás (undo) funkciók, függvényhívások kezelése.
    *   **Sor (Queue)**: Szintén korlátozott hozzáférésű lista.
        *   **FIFO (First-In, First-Out)** elv: mindig a legrégebben beszúrt (első) elemet vehetjük ki.
        *   Alkalmazása: nyomtatási sorok, várakozási sorok, szélességi bejárás.
    *   **Prioritási sor (Priority Queue)**: Az elemek érkezési sorrendje lényegtelen, a cél az, hogy a kimenetnél mindig a maximális (vagy minimális) prioritású elemet vegyük ki.
        *   Alapvető műveletei: `BESZÚR`, `MAX` (vagy `MIN`), és `KIVESZ-MAX`.

- **Verem, Sor és Prioritási sor megvalósítása**
    *   **Verem megvalósítása**: Fix méretű tömbbel vagy láncolt listával implementálható. A `VEREMBE` (Push) és `VEREMBŐL` (Pop) műveletek futásideje $O(1)$.
    *   **Sor megvalósítása**: Tömbbel (gyakran körkörös tömbként) vagy láncolt listával valósítják meg. Két mutatót (fej és vége) tart nyilván, a beszúrás és törlés itt is $O(1)$ időt vesz igénybe.
    *   **Prioritási sor megvalósítása**:
        *   Naiv megvalósítás: Rendezetlen listán a beszúrás $O(1)$, de a keresés/kivétel $O(n)$. Rendezett listán a kivétel $O(1)$, de a beszúrás $O(n)$.
        *   Hatékony megvalósítás **Kupaccal (Heap)**: A kupac egy majdnem teljes bináris fa, amelyben minden csúcs értéke legalább akkora (maximum-kupac), mint a gyerekeié, így a maximális elem mindig a gyökérben van. 
        *   A kupac általában egy tömbben tárolódik, ahol egy adott $i$ indexű elem bal gyermeke a $2i$, jobb gyermeke a $2i+1$ pozíción van.
        *   Kupac esetén a prioritási sor `BESZÚR` és `KIVESZ-MAX` műveletei hatékonyak, **$O(\log n)$** futásidővel működnek (ahol a fa magassága $\log n$), míg a maximum lekérdezése $O(1)$ idejű.

```mermaid
flowchart LR
    subgraph Adatszerkezetek
    V[Verem - LIFO]
    S[Sor - FIFO]
    P[Prioritási sor]
    end
    V -->|Megvalósítás| T1[Tömb / Láncolt lista, O1]
    S -->|Megvalósítás| T2[Tömb / Láncolt lista, O1]
    P -->|Megvalósítás| K[Kupac fa / Tömb, O log n]
```

- **Fa ábrázolása és bejárása**
    *   **Fák reprezentációja**: Megvalósítható gyerek éllistával; "első fiú, apa, testvér" mutatókkal; vagy bináris fák esetén "apa, bal, jobb" mutatókkal.
    *   **Bináris keresőfa (BST)**: Olyan fa, ahol a bal oldali részfában kisebb, a jobb oldali részfában pedig nagyobb (vagy egyenlő) kulcsok helyezkednek el a szülőhöz képest.
    *   **Inorder fabejárás**: Bináris keresőfánál a "bal részfa -> gyökér -> jobb részfa" sorrendű bejárás növekvő sorrendben adja vissza az elemeket.

- **Gráf bejárások (Szélességi és Mélységi keresés)**
    *   **Szélességi keresés (Breadth-First Search - BFS)**:
        *   Célja egy $s$ kezdőcsúcsból elérhető összes csúcs bejárása, szintenként haladva.
        *   Menet közben kiszámolja a csúcsok távolságát (a legkevesebb élt tartalmazó út élszámát) a kezdőponttól.
        *   A feldolgozásra váró csúcsokat egy **Sor (Queue)** adatszerkezetben tárolja.
    *   **Mélységi keresés (Depth-First Search - DFS)**:
        *   Célja a gráf bejárása úgy, hogy egy adott ágon a lehető legmélyebbre megy, mielőtt visszalépne.
        *   Minden $v$ csúcshoz időkódokat rendel: egy $d[v]$ **elérési időpontot** (amikor beszürkítjük), és egy $f[v]$ **elhagyási időpontot** (amikor a szomszédok vizsgálata befejeződik és befeketítjük).
        *   Futásideje $\Theta(V+E)$, ahol $V$ a csúcsok, $E$ az élek száma.
        *   A bejárás egy **mélységi erdőt** hoz létre, és az éleket négy kategóriába sorolja: **faélek** (a mélységi erdő élei), **visszamutató élek** (ősre mutatnak), **előremutató élek** (leszármazottra mutatnak, ami nem faél), és **keresztélek**.

- **A mélységi keresés alkalmazásai**
    *   **Topologikus rendezés**: 
        *   Egy $G=(V, E)$ irányított körmentes gráf (DAG) csúcsainak olyan lineáris sorba rendezése, amelyben ha létezik $(u, v)$ irányított él, akkor az $u$ csúcs megelőzi a $v$ csúcsot.
        *   *Megvalósítás DFS-sel*: A mélységi keresés futtatása során, amikor egy csúcs feldolgozása befejeződik (megkapja az $f[v]$ elhagyási időt), a csúcsot beszúrjuk egy láncolt lista elejére. A végeredmény ez a láncolt lista lesz.
    *   **Erősen összefüggő komponensek**:
        *   A mélységi keresés szintén hasznos ezen komponensek megtalálására (amikor egy megoldást meg kell találni egy feladatra, pl. útkeresés). 
        *   Megjegyzés: Irányítatlan gráfok sima (nem erősen) összefüggő komponenseinek meghatározására egy másik ismert modell a Diszjunkt-halmaz (Union-Find) adatszerkezet.

## A11. tétel: Programozási nyelvek összehasonlítása az alapvető programozási fogalmak megvalósításának és oktatási lehetőségeinek tekintetében: fordítás/értelmezés, típusok, automatikus és dinamikus változók, vezérlések (szelekciós, ismétléses, eljárás, paraméterátadás, rekurzió), adatszerkezetek, fájlkezelés, objektumorientáltság.

Forrás: Chollo jegyzet, NotebookLM, tankönyvek

- **Programozás oktatási lehetőségei és stratégiái**
    - A programozás tanításának célja nem csupán a kódolás, hanem az algoritmikus gondolkodás és problémamegoldás fejlesztése. 
    - **Oktatási stratégiák**:
        - *Feladattípus-orientált*: Konkrét feladatkörből (pl. matematika, teknőcgrafika, robotika) indul ki.
        - *Algoritmusorientált (ajánlott)*: A programozási tételeket, az algoritmus megtervezését teszi a középpontba, függetlenül a konkrét programnyelvtől.
        - *Nyelv- vagy hardverorientált, illetve mintapélda alapú*: Ezek ma már kevésbé ajánlottak, mert túlzottan nyelvfüggő ismereteket rögzítenek, vagy a kísérletezést helyezik a tudatos tervezés elé.
    - **Környezetek és átmenetek**: Az oktatás jellemzően vizuális, blokkalapú nyelvekkel (pl. Scratch, MakeCode) indul, majd fokozatos az áttérés a szövegalapú kódolásra (pl. Python, JavaScript, C++). Különböző online környezetek (replit, onlinegdb) és játékosított platformok (CodeCombat, CodinGame) is segítik a tanulást.

- **Fordítás (Kompilálás) és Értelmezés (Interpretálás)**
    - A magas szintű programozási nyelveken (angol szavakkal) írt forráskódot a gép processzora nem érti, azt gépi kóddá kell alakítani.
    - **Értelmező (Interpreter) nyelvek** (pl. Python, JavaScript): A forráskódot egy másik program (az értelmező) soronként, futás közben fordítja le és hajtja végre.  Lassabb futást eredményezhet, de a kódolás és tesztelés gyorsabb, platformfüggetlen.
    - **Fordító (Compiler) nyelvek** (pl. C++, Java): A teljes forráskódot futtatás előtt egy fordítóprogram gépi kóddá alakítja (pl. `.exe` fájl). Ez gyorsabb futást biztosít, de a fordítási folyamat időt vesz igénybe.

```mermaid
flowchart TD
    A[Forráskód (Magas szintű nyelv)] --> B{Működési elv}
    B -->|Értelmező (Interpreter)| C[Soronkénti fordítás és azonnali futtatás <br/> pl. Python]
    B -->|Fordító (Compiler)| D[Teljes kód lefordítása gépi kóddá <br/> pl. C++]
    D --> E[Futtatható állomány exe]
    E --> F[Futás]
```

- **Típusok, automatikus és dinamikus változók**
    - **Változók és értékadás**: A programok adatait változókban tároljuk, melyek értékét az egyenlőségjellel (`=`) adjuk meg. Az értékadás mindig a jobb oldal kiértékelésével kezdődik.
    - **Alaptípusok**: Szöveg/karakterlánc (`str`), egész szám (`int`), lebegőpontos valós szám (`float`), és logikai (`bool` - True/False).
    - **Típuskonverzió**: Pythonban a bekért adat mindig szöveg, amit számoláshoz konvertálni kell (pl. `int()`).
    - **Dinamikus típusadás (Python)**: A Pythonban a változókat nem kell előre deklarálni, és a típusuk futás közben is megváltozhat a kapott érték alapján.
    - **Statikus típusadás (pl. C++)**: A forráskódban a változó létrehozásakor kötelező megadni a típust (pl. `int evek_szama;`), amely később nem változhat.

- **Vezérlések (Szelekciós, Ismétléses, Eljárás, Rekurzió)**
    - **Szelekciós vezérlés (Elágazások)**: Biztosítja, hogy a program eltérő feltételek esetén másként viselkedjen (`if - else`, azaz ha - különben). *C++ esetén a blokkokat kapcsos zárójelek `{}` jelölik, míg Pythonban a kötelező behúzás (indentálás) strukturálja a kódot.*
    - **Ismétléses vezérlés (Ciklusok)**: 
        - *Feltételes ciklus (`while`)*: Addig fut, amíg a megadott feltétel igaz. 
        - *Bejárós/Számlálós ciklus (`for`)*: Egy adatszerkezet (pl. lista) elemein lépked végig egyesével.
    - **Eljárás és paraméterátadás**: Az ismétlődő vagy logikailag egybetartozó kódrészleteket kiszervezzük. Az **eljárás** (Pythonban `def`) egy névvel azonosított alprogram, aminek nincs visszatérési értéke. A zárójelben adhatjuk át neki a külső **paramétereket**, amikkel az eljárás dolgozik.
    - **Függvény**: Olyan alprogram, amely a feladat elvégzése után a `return` utasítással egy konkrét értéket ad vissza a hívás helyére (fekete doboz elv).
    - **Rekurzió**: Amikor egy eljárás vagy függvény a probléma megoldása során önmagát hívja meg (megfelelő kilépési feltétellel).

- **Adatszerkezetek**
    - Az összetartozó adatok tárolására szolgálnak.
    - **Lista**: Elemek rendezett, indexált sorozata (pl. ``). Lehet többdimenziós is (listák a listában).
    - **Szótár (Dictionary)**: Kulcs-érték párokat (key-value) tároló adatszerkezet (pl. `{'név': 'Dezső', 'kor': 17}`). Kényelmesebbé és olvashatóbbá teszi az adatok elérését, mint a sima lista.

- **Fájlkezelés**
    - A programok a háttértáron lévő adatokból is dolgozhatnak (pl. `.txt` kiterjesztésű szövegfájlok).
    - A Pythonban a fájlok megnyitása (`open`), soronkénti beolvasása, és az adatok szétválasztása (pl. `split` utasítással) alapvető művelet az adatszerkezetek (listák, szótárak) feltöltéséhez.

- **Objektumorientáltság (OOP)**
    - Az objektumorientált programozás (OOP) egy magasabb szintű absztrakció, ahol a valós világ elemeit **objektumokként** modellezzük.
    - **Osztály (Class)**: Egy sablon vagy tervrajz, ami leírja az adott típusú objektumok tulajdonságait és viselkedését (Pythonban `class` kulcsszó).
    - **Konstruktor**: Az osztályból az objektum (példány) létrehozásakor lefutó speciális függvény (Pythonban `__init__`).
    - **Tulajdonságok (Attributumok)** és **Metódusok**: Az osztályhoz tartozó adatok (pl. `self.vezetéknév`) és a velük dolgozó belső függvények (eljárások), amik mindig megkapják a `self` paramétert (magát az objektumot).

## A12. tétel: Weboldalkészítés. Szabványok, érvényesség. HTML, szövegek, hivatkozások, oldalszerkezet elemek, felsorolások, táblázatok, űrlapok, beágyazott elemek.  CSS, kijelölések. A dobozmodell részei, méretezése, a körvonal. A háttérkép, szegélykép formázása. Öröklés. Rangsor. Helyzetmegadás. Nyomtatási stíluslap. Reszponzív design alapjai. Akadálymentesség.

Forrás: Webterv BSc, NotebookLM, tankönyvek

- **Weboldalkészítés, Szabványok, Érvényesség**
    - A világhálón jellemzően a **HTML** (HyperText Markup Language - Hiperszöveges leíró nyelv) jelölőnyelvet használjuk a weboldalak tartalmának és struktúrájának (pl. címsorok, bekezdések, űrlapok) leírására. 
    - A kinézetet és a formázást a **CSS** (Cascading Style Sheets - Lépcsőzetes stíluslapok) végzi.
    - **Szabványok**: A W3C (World Wide Web Consortium) által alkotott dokumentumok (pl. HTML5, CSS3) biztosítják, hogy a weboldalak eszköz- és böngészőfüggetlenül, egységesen működjenek.
    - **Érvényesség (Validáció)**: Az érvényes (valid) kód megfelel a deklarált szabályrendszernek (DTD - Document Type Definition), amit a fájl elején a `<!DOCTYPE html>` jelöl. Az érvényesség a W3C validátoraival ellenőrizhető.

- **HTML, szövegek formázása**
    - A HTML tagekből (címkékből) áll, melyek kacsacsőrök között helyezkednek el. Egy elem általában nyitó (`<p>`) és záró (`</p>`) tagből áll, a kettő között van a tartalom. Vannak üres (önzáró) elemek is, pl. a `<meta>` vagy a `<br>`.
    - **Tagolás**: `<p>` (bekezdés), `<br>` (sortörés), `<wbr>` (feltételes sortörés), `<pre>` (előreformázott szöveg, pl. vers vagy kód). A HTML alapértelmezésben a több szóközt és sortörést egyetlen szóközre vonja össze.
    - **Címsorok**: `<h1>`-től `<h6>`-ig. Az oldal vázlatát adják, a `<h1>` a legfontosabb (általában oldalanként egy van belőle). Nem vizuális formázásra valók.
    - **Kiemelések**: `<em>` (hangsúlyozás), `<strong>` (erős kiemelés), `<b>` (figyelemfelhívás), `<mark>` (vizuális kiemelés), `<s>` (idejét múlt tartalom), `<u>` (helytelen szöveg).

- **Hivatkozások (linkek)**
    - Két fő része a forrás és a cél.
    - Az `<a>` taggel hozható létre. Legfontosabb paraméterei: `href` (cél URL vagy fájlnév), `target` (hol nyíljon meg).
    - A `target` értékei: `_self` (ugyanabban a keretben, ez az alapértelmezés), `_blank` (új lapon/ablakban), `_parent` (szülőkeretben), `_top` (legfelső szinten).
    - **Oldalon belüli ugrás (Töredék/Könyvjelző)**: Egy elem `id` paraméterére tudunk hivatkozni a kettőskereszt használatával (pl. `href="#bevezeto"`).
    - **További lehetőségek**: e-mail küldés (`mailto:`), vagy letöltés (`download` attribútum).

- **Oldalszerkezet elemek (Szemantikus web)**
    - Céljuk az oldal logikai részeinek egyértelmű azonosítása (hasznos a keresőmotoroknak és a felolvasóknak is).
    - `<main>`: az oldal egyetlen, fő tartalmi szakasza.
    - `<section>`: általános tartalmi szakasz.
    - `<article>`: önálló, független tartalmi egység.
    - `<figure>` és `<figcaption>`: erősen kapcsolódó tartalom (pl. ábra, diagram, kód) és annak felirata.

- **Felsorolások és Táblázatok**
    - Sorszámozott lista: `<ol>`, elemei az `<li>`-k. Sima (jelölős) lista: `<ul>`.
    - **Táblázatok**: A `<table>` jelöli, ezen belül `<tr>` a sor, `<th>` a fejléc cella, és `<td>` az adatcella.
    - Cellák összevonása: `rowspan` (függőleges, sorok összevonása) és `colspan` (vízszintes, oszlopok összevonása).
    - Részei: `<thead>` (fejléc rész), `<tbody>` (törzs), `<tfoot>` (lábléc).

- **Űrlapok (Forms)**
    - A felhasználói adatbevitel eszközei. A `<form>` tag fogja össze. Paraméterei: `action` (feldolgozó URL), `method`, `enctype`, `novalidate` (ellenőrzés kikapcsolása), `autocomplete`.
    - **Mezők**: `<input>` (típusa lehet text, email, url stb.), `<textarea>` (több soros szövegmező), `<select>` (legördülő lista), `<datalist>`.
    - A mezők logikai csoportosítására a `<fieldset>`, a csoport feliratozására a `<legend>` szolgál.
    - Validációs álosztályok: `:valid` (helyesen kitöltött), `:invalid` (helytelen), `:in-range`, `:out-of-range`.

- **Beágyazott elemek (Képek és Média)**
    - **Kép (`<img>`)**: Kötelező paraméterei az `src` (elérési út) és az `alt` (alternatív szöveg, ami akkor jelenik meg, ha a kép nem töltődik be, illetve a felolvasó programok ezt olvassák fel). Célszerű a `width` és `height` (szélesség, magasság) megadása a weblap ugrálásának elkerülésére.
    - **Kliensoldali képtérkép**: Egy képen belüli kattintható (interaktív) területek definiálása. A `<map>` taggel hozzuk létre, ezen belül `<area>` tag határozza meg az alakzatot (`shape="rect|circle|poly"`), a koordinátákat (`coords`) és a hivatkozást (`href`).
    - **Videó és Audió (`<video>`, `<audio>`)**: HTML5-ben beépített lejátszók. Paramétereik: `controls` (vezérlőgombok mutatása), `autoplay` (automatikus indulás), `loop` (ismétlés), `muted` (elnémítva indul), `poster` (kezdőkép videóhoz). A konkrét médiafájlt a `<source>` taggel adjuk meg.
    - **Külső erőforrások**: `<iframe>` (másik weblap beágyazása egy keretbe), régebbi, plugin alapú beágyazások: `<embed>`, `<object>`.

- **CSS Kijelölések (Szelektorok)**
    - Azt határozzák meg, hogy a CSS szabály mely HTML objektumra vonatkozzon.
    - **Típuskijelölő**: egy konkrét HTML taget választ ki (pl. `p {color: blue;}`).
    - **Azonosító (ID) kijelölő**: egy konkrét, egyedi `id`-vel rendelkező elemet választ ki (pl. `#kor`).
    - **Osztálykijelölő**: egyező `class` attribútumú elemeket jelöl ki (pl. `.gomb`).
    - **Univerzális kijelölő**: `*` (minden elemre vonatkozik).
    - Álosztályok: pl. kapcsolat alapján (`:root`, `:empty`, `:not`).

- **A dobozmodell részei, méretezése, körvonal, háttérkép, szegélykép**
    - A W3C előírásai szerint a weblap minden eleme egy téglalap alakú doboz.
    - **Részei belülről kifelé**: Tartalom (Content) -> Belső térköz (`padding`) -> Szegély (`border`) -> Külső margó (`margin`).
    - **Méretezés**: A `width` (szélesség) és `height` (magasság) tulajdonságokkal. Az `auto` érték esetén a böngésző automatikusan méretez. A `margin: auto` segítségével az elem vízszintesen középre is igazítható.
    - **Körvonal (outline)**:  Hasonló a szegélyhez, de nem foglal extra helyet a dobozméretben, a szegélyen kívül helyezkedik el.
    - **Háttérkép és Szegélykép**:  A CSS-ben a `background-image: url(...)` segítségével adhatunk a doboznak hátteret, a `border-image` tulajdonsággal pedig egy képet oszthatunk szét a szegély vonalán. Maga a klasszikus szegély pl. a `border: 5px double blue;` paranccsal adható meg.

- **Öröklés és Rangsor**
    - **Öröklés**: Ha egy elemnél nem adunk meg egy tulajdonságot, az a szülőjétől örökölheti (pl. betűszín). Ha egy alapvetően nem öröklődő jellemzőt (pl. szegélyt) akarunk örökíteni, az `inherit` kulcsszót használjuk. Az eredeti (alap) érték visszaállítása az `initial` kulcsszóval történik.
    - **Rangsor (Kaszkádolás)**: Ha egy elemre több egymásnak ellentmondó stílusdefiníció is vonatkozik, a CSS egy pontrendszer alapján dönt:
        1. Származás és fontosság (az `!important` kulcsszó felülbírál mindent).
        2. Egyediség (Specificitás): Egy ID kijelölő erősebb, mint egy osztály, az osztály erősebb a sima HTML tagnél.
        3. Kódbeli sorrend: Egyenlő feltételek esetén a legkésőbb beolvasott (legalsó) szabály győz.

- **Helyzetmegadás (Positioning)**
    - A CSS `position` tulajdonsága. Értékei: `static` (alapértelmezett beolvasási sorrend), `relative` (eredeti helyéhez képest eltolt), `absolute` (a legközelebbi pozícionált őséhez képest elhelyezett, kikerül a normál folyamatból), `fixed` (a képernyőhöz rögzített), `sticky` (görgetéskor fixálódik).

- **Nyomtatási stíluslap**
    - A CSS-ben a `@media print` direktívával (vagy `<link media="print">` segítségével) határozható meg. Célja, hogy a papírra nyomtatott weblap olvashatóbb legyen (pl. elrejtjük a navigációs menüket, videókat, eltávolítjuk a felesleges háttérképeket a festéktakarékosság érdekében).

- **Reszponzív design alapjai**
    - A weboldalakat ma már asztali monitoron, tableten és okostelefonon (különböző kijelzőméretekkel) is nézzük.
    - A reszponzív design (RWD) célja, hogy a tartalom és a weboldal rácsszerkezete dinamikusan igazodjon az aktuális képernyőmérethez, biztosítva a tökéletes olvashatóságot és használhatóságot. 

- **Akadálymentesség**
    - Célja, hogy a weboldalakat mindenki (beleértve a fogyatékkal élőket, vagy a régebbi eszközöket, felolvasószoftvereket használókat) megfelelően tudja használni. A WCAG (Web Content Accessibility Guidelines) irányelvei négy kategóriába sorolhatók:
    1. **Észlelhetőség**: Biztosítani kell szöveges alternatívát (pl. az `alt` attribútum a képeknél), az idő alapú médiához (videó) feliratozást. A megfelelő kontraszt elengedhetetlen, a tartalom nem közvetíthet információt csupán egyetlen színnel vagy hanggal.
    2. **Működtethetőség**: A felület legyen billentyűzettel (tabulátorral) is teljes körűen bejárható.
    3. **Érthetőség**: Meg kell adni a dokumentum nyelvét (`<html lang="hu">`) a felolvasóprogramok miatt, értelmezni kell a rövidítéseket (`<abbr>`) és szokatlan kifejezéseket (`<dfn>`). Az adatbekérésnél (űrlapokon) segíteni kell a hibamegelőzést (AA, AAA szintű szabályok).
    4. **Robusztusság**: A tartalom legyen megbízhatóan értelmezhető (szintaktikailag helyesen lezárt tagek, egyedi ID-k, szabványos kód), hogy minden jelenlegi és jövőbeli segítő technológia fel tudja dolgozni.

## A13. tétel: A releváns és megbízható információ megszerzése, etikus kezelése. Az álhírek terjedésének okai, a hamis információk felismerése. A szűrőbuborék működése. Szerzői jogok. 

Forrás: Cholló tárgya, infó érettségi tételek, tankönyvek

- **A releváns és megbízható információ megszerzése**
    - A mindennapi életben és a tanulás során az információ gyors és pontos megszerzése elengedhetetlen. Bár az interneten szinte végtelen mennyiségű adat (több száz ExaByte) érhető el, a megfelelő információ megtalálásához hatékony keresési stratégiákra van szükség.
    - **Keresési módszerek**:
        - *Kulcsszavas keresés*: Keresőszerverek (pl. Google, Bing) használata, ahol a találatok szűkítése érdekében érdemes minél pontosabb kifejezéseket, vagy logikai operátorokat (AND, OR, idézőjelek) használni.
        - *Tematikus keresés*: Linkgyűjtemények (pl. lap.hu) és katalógusok használata, ahol a témák fő- és alcsoportokba vannak rendezve.
    - **Megbízhatóság és hitelesség**: A kapott találatok nem feltétlenül igazak. Az információ *hiteles*, ha a közzétevője megbízható és felelősséget vállal érte. A teljes *megbízhatósághoz* azonban az igazságtartalom vizsgálata is szükséges (több forrás és racionális érvek alapján).
    - **Bizalmat növelő tényezők**: Profi megjelenés, átlátható felépítés, logikus érvelés, ismert szerző és hivatkozott szakirodalom. *Figyelem: a profi átverők (scammerek) is előszeretettel használják ezeket a dizájnelemeket a hitelesség látszatának keltésére.*

- **Az álhírek (Fake news) és a Hoaxok terjedésének okai**
    - Az álhíreket és megtévesztő információkat (féknyúz, hoax) sokszor azzal a céllal hozzák létre, hogy minél többen kattintsanak az oldalra, növelve ezzel a reklámbevételeket, vagy hogy tudatosan befolyásolják, esetleg pánikba ejtsék a felhasználókat.
    - **Miért terjednek olyan gyorsan?** 
        - Egy kutatás szerint a felhasználók a kamuhíreket **70%-kal nagyobb valószínűséggel osztják meg**, mint a valós híreket.
        - Ennek oka, hogy az álhírek sok újdonságot tartalmaznak, és nagyon erős érzelmi reakciókat (düh, meglepettség, félelem) váltanak ki az olvasóból.
        - **Cenzúra-illúzió**: Sokan hisznek abban, hogy az "igazságot elhallgatják", ezért az ismerősök által megosztott, hivatalos médiának ellentmondó (valótlan) hírek hitelesebbnek, egyfajta titkos tudásnak tűnnek.

- **A hamis információk felismerése (Leleplezés)**
    - Az álhírek és adathalász (phishing) oldalak kiszűrése körültekintést igényel. 
    - **6 jótanács az információk ellenőrzésére**:
        1. **Forrás ellenőrzése**: Ki tette közzé? Megbízható-e a szerző vagy a weboldal?.
        2. **Dátum és aktualitás**: Gyakori megtévesztés, hogy egy régi (elévült) cikket osztanak meg újra, aktuálisként beállítva (pl. évtizedekkel ezelőtti hírek újrahasznosítása).
        3. **Tény vagy vélemény?**: Szét kell választani az objektív tényállítást a szerző szubjektív véleményétől.
        4. **Több forrás összevetése**: Ha egy hír igaz, más, megbízható nagy hírportálokon vagy könyvtári adatbázisokban is szerepelnie kell.
        5. **Cím és képek vizsgálata**: A szenzációhajhász, csupa nagybetűs, túlzó címek (pl. "Soha nem hiszed el...") gyanúra adnak okot. A képek is lehetnek manipuláltak (pl. képszerkesztővel módosítottak vagy Mesterséges Intelligenciával, "deepfake" technológiával generáltak).
        6. **Rejtett szándék**: Álcázott reklámok vagy vírusok is állhatnak a háttérben. Ha túl szép, hogy igaz legyen (pl. "Ingyen telefon mindenkinek"), akkor szinte biztosan adathalászatról van szó.

```mermaid
flowchart TD
    A[Információ / Hír olvasása] --> B{Szenzációhajhász a cím?}
    B -->|Igen| C[Erős gyanú álhírre]
    B -->|Nem| D{Szerző / Webcím ismert?}
    
    C --> D
    
    D -->|Nem / Furcsa URL| E[Valószínűleg átverés]
    D -->|Igen| F{Több hiteles forrás is megerősíti?}
    
    E --> G[Információ elvetése]
    F -->|Nem| G
    F -->|Igen| H[Megbízható információ]
```

- **A szűrőbuborék (Véleménybuborék) működése**
    - A közösségi oldalak és keresőmotorok algoritmusainak legfőbb célja, hogy a felhasználó minél több időt töltsön a platformon.
    - Az algoritmusok folyamatosan rögzítik a kattintásainkat, kedveléseinket, tartózkodási helyünket (digitális lábnyom), és **csak olyan tartalmakat dobnak fel, amelyek megegyeznek az érdeklődésünkkel és a világképünkkel**.
    - **A probléma**: A felhasználók virtuális buborékba záródnak, ahol szinte csak az övékével megegyező véleményekkel találkoznak. Emiatt megszűnik a kulturált, egészséges társadalmi vita, és torzul a valóságérzékelés, hiszen a rendszer elrejti előlük az ellentétes vagy eltérő nézőpontokat.

- **Etikus információkezelés és Szerzői jogok**
    - **Etikus megosztás**: Posztolás előtt mindig mérlegelni kell, hogy az adott tartalom megosztása nem sért-e személyiségi jogokat. Mások képének, titkainak beleegyezés nélküli megosztása (pl. szexting anyagok kikerülése) súlyos pszichológiai és jogi következményekkel járhat.
    - **Szellemi tulajdon és Plágium**: Az információszerzés során tisztelni kell mások munkáját. Tilos mások műveit (kép, szöveg, szoftver) sajátként publikálni.
    - **Szerzői jog**: A szoftver, a szöveg, a zene és a kép a szerző szellemi alkotása, ami a létrejöttének pillanatától szerzői jogvédelem alatt áll. Erről a jogról a szerző nem mondhat le, de a felhasználás feltételeit licenszszerződésekben szabályozhatja.
    - **Szabad felhasználás**: Oktatási és magáncélokra a jogszabályok (bizonyos korlátok közt) megengedik a védett művek ingyenes használatát, de a hivatkozást, forrásmegjelölést ekkor is fel kell tüntetni. Prezentációkhoz érdemes eleve jogtiszta, ingyenes kép- és hangadatbázisokat (pl. Pixabay, Unsplash, ncs.io) használni.
    - **Szoftverek licencelési formái**:
        - *Kereskedelmi (Tulajdonosi)*: Megvásárolt, zárt kódú szoftverek.
        - *Shareware*: Korlátozott ideig vagy funkciókkal, ingyenesen kipróbálható programok.
        - *Freeware*: Szabadon, ingyenesen használható és terjeszthető szoftverek.
        - *Open Source (Nyílt forráskódú)*: Ingyenes, szabadon módosítható és továbbfejleszthető szoftverek.

## A14. tétel: A digitális függőségek típusai, kialakulása, és következményei. 

Forrás: Cholló tárgya, tankönyvek, NotebookLM

- **A függőség fogalma és általános jellemzői**
    - A függőség alapvetően ragaszkodást, hozzászokást, szükségletet jelent.
    - Kóros (szenvedélybetegség vagy addikció) akkor lesz, ha tartósan ismétlődik, uralja a személy gondolkodását és érzéseit, a viselkedést pedig a negatív, káros következmények ellenére is kényszeresen hajtja végre (kontrollvesztés).
    - Jellemző rá a **tolerancia** (egyre növekvő mértékű, intenzitású cselekvés kell a kívánt öröm/eufória eléréséhez), az élet egyéb területeinek elhanyagolása, valamint az időszakos szüneteltetés esetén fellépő **megvonási tünetek** (pl. szorongás, pánik).

- **A digitális függőségek kialakulásának okai**
    - A digitális függőségek a viselkedési függőségek csoportjába tartoznak. Maga a függőség tárgya többnyire nem az eszköz (pl. az okostelefon), hanem a rajta lévő, képernyőn futó program vagy tartalom.
    - **Biológiai háttér**: A sikerélmények (pl. egy játékban vagy egy kapott „lájk” esetén) **dopamint** (boldogsághormont) szabadítanak fel az agyban, ami megerősíti a viselkedést. A függő embereknél a középagyi jutalmazó rendszer alulműködik, így a természetes ingerek már nem okoznak örömet, és a túlingerlés miatt a receptorok érzékenysége csökken (egyre erősebb inger kell). Kockázati tényező a gyermekkori **impulzivitás és a jutalomkésleltetési képtelenség** is.
    - **Pszichológiai háttér**: A függőség evolúciós értelemben a belső feszültség enyhítését célzó pótcselekvés. Gyakran a mindennapi problémák, stressz, unatkozás, szorongás vagy depresszió elől való menekülést szolgálja. Hátterében állhat a bizonytalan szülői kötődés, a gyermekkori traumák, a szégyenérzet elkerülése, az érzelmi függőség, vagy akár egy túlzottan szigorú, netán elhanyagoló nevelési stílus is.

- **A digitális függőségek főbb típusai**
    - **Képernyőfüggőség (és okostelefon-függőség)**: Generális függőség, ami az eszközökön megjelenített (sokszor mozgó, interaktív) tartalmak addiktív fogyasztását jelenti. Jellemzője az információk kényszeres, folyamatos ellenőrzése, és a **FoMO** (Fear of Missing Out - félelem attól, hogy kimaradunk valami fontosból), valamint a **nomofóbia** (félelem a mobiltelefon hiányától).
    - **Problémás közösségimédia-használat**: Az embert a közösséghez tartozás (jutalomvezérelt) vagy a magány elkerülésének (félelemvezérelt) vágya hajtja. A felhasználó hajjlamos egy idealizált online avatárt (énképet) létrehozni, és önértékelését a kapott lájkoktól teszi függővé. A mások által posztolt tökéletesnek tűnő élettel való folyamatos összehasonlítás viszont növeli az elégedetlenséget és a szorongást.
    - **Digitális játékfüggőség (Videójáték-függőség)**: A WHO által elismert mentális rendellenesség. A játékok nagyon erős addiktív potenciállal bírnak: egyértelmű célokat, folyamatos kontrollt, azonnali visszajelzéseket (jutalmakat) és közösségi élményt adnak, ezáltal kielégítik a valós életből esetleg hiányzó kompetencia és autonómia szükségletét (flow-élmény). Sok játék mikrotranzakciós (vásárlási) modellt is használ, ami anyagi problémákhoz is vezethet.
    - **Pornófüggőség**: A kíváncsiság és a magány csökkentése hajtja, de a társadalom kettős mércéje miatt különösen nagy szégyenérzettel jár, ami tovább nehezíti a leszokás.
    - **Egyéb típusok**: Online vásárlásfüggőség, kényszeres információgyűjtés, online kapcsolattartás-függőség.

- **A túlzott digitális eszközhasználat következményei**
    - **Tanulási és kognitív problémák**: A **multitasking** (több dolog egyidejű végzése) és az állandó megszakítások (pl. értesítések) miatt csökken a figyelem, a koncentráció, romlik az emlékezet, és megnő a stresszszint (digitális technostressz). A sok vizuális tartalom gátolja a képzelőerő és a kreativitás fejlődését, és a felhasználók elszoknak a hosszabb, elmélyült fókuszálást igénylő (pl. "száraz") tanulástól.
    - **Társas kapcsolatok romlása**: A **phubbing** (a velünk lévő személyek ignorálása a mobilozás miatt) rontja az emberi kapcsolatokat. Mivel a kommunikáció javarészt online zajlik, kevésbé fejlődnek ki a jelenléti kommunikációhoz elengedhetetlen képességek (empátia, tapintat, nonverbális jelek olvasása).
    - **Fizikai és pszichés tünetek**: Kialvatlanság, magányosság, agresszívebb viselkedés. Fizikai szinten mozgásszervi (gerinc, derék, nyak), szem- és látásproblémákat, esetleg étkezési zavarokat okozhat. 

- **Megelőzés és kezelési lehetőségek**
    - **Megelőzés**: A legfontosabb a megfelelő, elfogadó, de kereteket állító családi környezet és a biztonságos kötődés kialakítása. 0-3 éves korig a digitális eszközök használata egyáltalán nem javasolt, később is indokolt a szülői felügyelet (aktív mediáció). Teljes tiltás helyett **időkorlátokat** érdemes beállítani (pl. játékmenetek száma), és valós, vonzó offline alternatívákat (sport, kirándulás, társasjáték) kell biztosítani.
    - **Kezelés**: Az első lépés, hogy a függő felismerje és beismerje a problémát, valamint akarjon változtatni. Növelni kell az érzelemregulációt és az önkontrollt (pl. mindfulness, relaxáció segítségével). El kell hárítani a függőséget kiváltó pszichológiai okokat, és ki kell találni, miként pótolható a függőség adta sikerélmény a valós életben. A gyógyulás egy hosszú folyamat, ami apró lépésekből áll, és amelyhez elengedhetetlen egy támogató környezet (és szükség esetén szakember) bevonása.

## A15. tétel: Az internetes zaklatás jellemzői, megelőzése, és kezelése.

Forrás: Cholló tárgya, tankönyvek, NotebookLM

- **Az internetes zaklatás (Cyberbullying) fogalma és általános jellemzői**
    - **Definíció**: Valamely személlyel szemben hosszabb időn keresztül, erőfölénnyel történő, emberi méltóságot sértő agresszió, melynek célja megfélemlítő, ellenséges, megalázó vagy támadó környezet kialakítása.
    - **Célpontok (Áldozattá válás)**: Gyakrabban válnak áldozattá a szorongóbb, érzékenyebb, csendesebb, alacsonyabb önbecsüléssel rendelkező, magányosabb gyermekek. Sok esetben a bántalmazás fő oka a csoportnyomás és a megfelelési vágy, a közösség pedig a legkevesebb kapcsolati szálon kötődő tagját próbálja meg kivetni.
    - **Formái**: Megvalósulhat lejáratás (pletykák, titkok megosztása), lángháború (dühös viták), kiközösítés, becsapás, vagy identitáslopás révén is, amikor a zaklató álprofilt hoz létre az áldozat nevében, és azzal követ el sértő vagy bűncselekménynek minősülő tetteket.

- **Az online zaklatás speciális (hagyományostól eltérő) jellemzői**
    - **Személyes érintkezés és metakommunikáció hiánya**: A zaklató nem szembesül közvetlenül az áldozat szenvedésével, így csökken a morális kontrollja, szégyenérzete és bűntudata, az áldozat pedig „dehumanizálódhat” a szemében.
    - **Anonimitás**: Az elkövető könnyen elrejtőzhet a digitális térben, így olyanok is bántalmazóvá válhatnak, akik a való életben ezt nem mernék felvállalni.
    - **Térbeli és időbeli korlátok hiánya**: A zaklatás személyes találkozás nélkül is megvalósítható, és a bántó tartalmak olyankor is gyűlnek, amikor az áldozat nem is elérhető (nincs online). Nehezebb elmenekülni előle, ezáltal érzelmileg sokkal megterhelőbb.
    - **Nagy nyilvánosság és gyors terjedés**: A tartalmak pillanatok alatt hatalmas tömegekhez juthatnak el, ami növeli a megalázottságot. A beavatottakon kívüliek (szülők, tanárok) ugyanakkor sokkal nehezebben veszik észre a folyamatot.
    - **Súlyos következmények**: A folyamatos fenyegetettség miatt a zaklatás az iskolai teljesítmény romlásához, depresszióhoz, szomatikus tünetekhez, szélsőséges esetben pedig akár öngyilkossághoz is vezethet.

- **A zaklatás megelőzése (Prevenció)**
    - **Pozitív osztálylégkör kialakítása**: A pedagógusnak fel kell lépnie a folyamatos – akár ironikus – sértegetések, „savazások” ellen. Toleráns, megértő környezetet kell teremteni, fejlesztve a diákok empátiás és kommunikációs készségeit, valamint impulzuskontrollját.
    - **A potenciális áldozat segítése**: A peremre szorult, magányos diákokat dicsérettel, személyre szabott feladatokkal és sikerélményekhez juttatással kell támogatni, hogy nőjön az önbizalmuk és a megbecsülésük a társak körében.
    - **Oktatás és érzékenyítés**: A tanórákon vagy projektnapokon beszélni kell az online veszélyekről. Alkalmazhatók drámapedagógiai módszerek, szerepjátékok, vagy külső szakemberek (pl. rendőrök, ügyvédek) bevonása. Tisztázni kell, hova fordulhatnak segítségért (pl. Kék Vonal, tanárok).
    - **A szülők oktatása**: Sok szülő nincs tisztában a digitális veszélyekkel, így az iskolának érdemes képzéseket szerveznie számukra, felhívva a figyelmet arra, hogyan vigyázhatnak gyermekeikre.
    - **Kortársmentor (kortárssegítő) programok**: A fiatalok sokkal szívesebben kérnek segítséget a velük egykorúaktól. A kiképzett kortársmentorok feladata a kirekesztett diákok bevonása, a problémák észlelése és az áldozatok lelki támogatása.
    - **Szabályozás és bizalom**: Az intézmény házirendjében is egyértelműen szabályozni kell a zaklatás kérdését. Elengedhetetlen egy olyan bizalmi légkör, ahol a diák nem fél segítséget kérni a tanárától.

- **A megtörtént eset kezelése (Intervenció)**
    - A cél nem a zaklatók azonnali kriminalizálása, hanem az áldozat fájdalmának enyhítése, az elkövető viselkedésének normalizálása, és a résztvevők visszaterelése a normális iskolai életbe.
    - **Bizonyítékok mentése és a kommunikáció megszakítása**: Az áldozat készítsen másolatot (képernyőképet) a zaklató tartalmakról. Ne reagáljon az üzenetekre, tiltsa le a zaklatót, jelentse a felületeket a szolgáltatónak, majd egy időre lépjen hátrébb az online tértől.
    - **Támogatók viselkedése az online térben**: A családtagok, barátok és tanárok ne álljanak le nyilvánosan vitatkozni a zaklatókkal a kommentszekciókban, mert ez csak ront a helyzeten. A támogatást privát üzenetekben vagy személyesen kell megadni.
    - **Külön beszélgetés az érintettekkel**: A pedagógus nyugodt körülmények között, külön-külön hallgassa meg az áldozatot és az elkövetőt. Az áldozatot biztosítani kell az együttérzésről és a védelemről (elkerülve az áldozathibáztatást). Az elkövetővel egyértelműsíteni kell a tett súlyát és a következményeket, cél a belátás és a bocsánatkérés elérése.
    - **Nyilvános megbeszélés (Resztoratív sérelemkezelés)**: Csak akkor javasolt az osztályban megbeszélni az esetet, ha arra az áldozat is készen áll, és beleegyezik. A folyamat a helyreállításra fókuszál: az áldozat elmondja, mit kér a társaitól, a zaklatók és a megfigyelők pedig megfogalmazzák az érzéseiket és azt, hogyan lehetett volna megelőzni a bántást.
    - **Utókövetés**: Néhány hét elteltével a pedagógusnak feltétlenül érdeklődnie kell a résztvevőknél, hogy valóban megoldódott-e a helyzet és jól érzik-e magukat.
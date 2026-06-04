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


## A5. tétel: Szövegszerkesztés és bemutatókészítés.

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
    A["Forráskód (Magas szintű nyelv)"] --> B{"Működési elv"}
    B -->|"Értelmező (Interpreter)"| C["Soronkénti fordítás és azonnali futtatás <br/> pl. Python"]
    B -->|"Fordító (Compiler)"| D["Teljes kód lefordítása gépi kóddá <br/> pl. C++"]
    D --> E["Futtatható állomány (.exe)"]
    E --> F["Futás"]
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

## B1. tétel: Robotika oktatása: Lego robotok felépítése (tégla. motorok, szenzorok), Lego robotok programozása. Vonalkövető robot építésének és programozásának lépései.

Forrás: RBF tananyaga, NotebookLM

- **Robotika az oktatásban**
    - A robotika oktatása nem csupán a technológia megismerését szolgálja, hanem fejleszti a **logikus-algoritmikus gondolkodást, a problémamegoldó képességet, a kreativitást és a kooperációt**.
    - A tanulás során a „cselekvés általi tanulás” (learning by doing) érvényesül. A diákok nyílt végű, valós problémákkal szembesülnek, ahol egy feladatnak (pl. eljutni egy pontból a másikba, kikerülni egy akadályt) többféle helyes megoldása, útvonala is lehet.
    - A Lego robotok (pl. LEGO Mindstorms EV3) rendkívül inspirálóak a korosztály számára (fiúknak és lányoknak egyaránt), és ideálisak csoportmunkára, ahol a diákok megoszthatják a szerepeket (pl. építő és programozó).

- **A Lego robotok felépítése**
    - Egy robot alapvető működési elve az **érzékelés – döntés (gondolkodás) – cselekvés** körön alapul. Ehhez megfelelő hardverelemekre van szükség.
    - **Tégla (Okostégla / „Agy”)**: A robot központi vezérlőegysége. Magában is programozható, de számítógéphez vagy tablethez is csatlakoztatható (kábellel, Wi-Fi vagy Bluetooth segítségével). Ez felel a *döntésért*.
    - **Szenzorok (Érzékelők)**: A környezetből gyűjtenek információkat (bemeneti adatok). Ilyenek például a fény- és színérzékelő, az ultrahangos távolságérzékelő, a giroszkóp, az érintésérzékelő vagy a hangérzékelő. Ezek felelnek az *érzékelésért*.
    - **Motorok (Beavatkozók / Manipulátorok)**: A döntés alapján a kimeneti cselekvést hajtják végre. A motorok mozgatják a kerekeket, lánctalpakat vagy a robotkarokat, így biztosítva a haladást és a fizikai munkavégzést.

```mermaid
flowchart TD
    S["Szenzorok (Érzékelés) <br> pl. fényérzékelő"]
    T["Okostégla (Döntés / Gondolkodás) <br> Vezérlőprogram"]
    M["Motorok (Cselekvés) <br> pl. kerekek hajtása"]

    S -->|Bemeneti adatok| T
    T -->|Kimeneti utasítás| M
    M -->|Környezet megváltoztatása| S
```

- **Lego robotok programozása**
    - Fontos alapelv, hogy a robot nem gondolkodik önállóan, mindig pontosan az ember által kapott **utasításokat (kódot) hajtja végre**.
    - **Blokkprogramozás**: Az oktatásban leggyakrabban vizuális, blokkalapú nyelveket használnak (pl. a LEGO saját szoftvere, LabView vagy Scratch). Az utasítások olyanok, mint a kirakós (puzzle) elemei: csak a megfelelő blokkok illeszthetők össze.
    - **A programozás alapvető elemei (vezérlési szerkezetek)**:
        - *Szekvencia*: Az utasítások (pl. menj előre, fordulj jobbra) egymás utáni, lépésről lépésre történő végrehajtása.
        - *Ciklusok (Ismétlések)*: Bizonyos blokkok többszöri végrehajtása (pl. „ismételd meg ötször”).
        - *Elágazások (Feltételek)*: A robot működés közben válaszút elé kerül, és egy feltétel (pl. szenzor által mért adat) alapján dönt. Például: *HA akadályt érzékel, AKKOR álljon meg, KÜLÖNBEN haladjon tovább*.
    - A folyamat része az **újratervezés – újraépítés – újraprogramozás** ciklusa. A diákok tesztelik a kódot, ha a robot letér az útról, felismerik a hibát, módosítják a programot, és újra próbálkoznak.

- **Vonalkövető robot építésének és programozásának lépései**
    - A vonalkövetés egy klasszikus, összetett robotikai feladat, amely a szenzorok használatára és az elágazásokra épül.
    - **Építési lépések**: 
        - Egy alapmodell (kerekekkel ellátott robot) megépítése.
        - A fény- vagy színérzékelő felszerelése. Fontos a megfelelő szög és a talajtól (vonaltól) mért megfelelő magasság beállítása, valamint a stabil rögzítés, hogy a szenzor pontosan tudjon mintát venni a felületről.
    - **Programozási lépések (Alfeladatokra bontás)**:
        1. *Alapmozgás*: Első lépésként a robot megmozdítása (pl. egyenesen haladás).
        2. *Megállás feltételre*: A robot addig haladjon, amíg el nem éri a vonalat (a fényérzékelő érzékeli a vonal színét), majd álljon meg.
        3. *Vonalkövetés logikája 1 szenzorral*: Mivel a robot csak azt látja, hogy a vonalon van-e vagy sem, a vonal szélén kell haladnia. 
            - *Algoritmus*: HA a szenzor nem érzékeli a vonalat (lelépett róla), AKKOR forduljon balra (a vonal felé). HA érzékeli a vonalat, AKKOR forduljon jobbra (kifelé a vonalról). Ez egy kicsit lassú, „rángató”, cikk-cakkos haladást eredményez a vonal peremén.
        4. *Vonalkövetés logikája 2 szenzorral (Finomítás)*: Ha a robot elejére két szenzort szerelünk, a mozgás sokkal folyamatosabbá tehető.
            - *Algoritmus*: HA mindkét érzékelő a vonalat (vagy a vonal melletti színt) látja, a robot haladjon egyenesen. HA csak a bal szenzor érzékeli a vonalat, forduljon balra. HA csak a jobb szenzor érzékeli, forduljon jobbra.

## B2. tétel: Mikrovezérlők oktatása: Arduino alapok: digitális portok használata, soros vonali kommunikáció, analóg jelek mérése.

Forrás: Kelemen tananyaga, NotebookLM

A megadott forrásdokumentumok alapján elkészítettem a 2. tétel részletes, Markdown formátumú kidolgozását.

- **Mikrovezérlők oktatása és az Arduino alapok**
    - A mikrovezérlő egyetlen lapkára integrált, korlátozott erőforrásokkal rendelkező komplett célszámítógép (tartalmaz processzort (CPU), memóriát (RAM, ROM) és perifériákat), amelyet kis méret, alacsony fogyasztás és adott beágyazott feladatokra történő optimalizálás jellemez.
    - A közoktatásban és a hobbiprojektekben elterjedt **Arduino** egy szabad szoftveres, nyílt forráskódú elektronikai fejlesztőplatform. Két fő komponense az Arduino kártya (amely pl. egy ATmega328P mikrovezérlőn alapul) és a Java alapú, ingyenes fejlesztői környezet (Arduino IDE).
    - **A program (Sketch) felépítése**: A C/C++ alapú programkódnak két kötelező függvénye van:
        - `setup()`: Az előkészítő (inicializáló) blokk, amely a bekapcsoláskor vagy újraindításkor (reset) csupán egyszer fut le. Itt állítjuk be a portok irányát vagy a soros kommunikáció sebességét.
        - `loop()`: A végtelen ciklusban, megszakítás nélkül ismétlődő főprogram, ez végzi az eszköz folyamatos vezérlését.

- **Digitális portok használata (I/O)**
    - Az Arduino általános célú be- és kimenetekkel (GPIO - General-Purpose I/O) rendelkezik, amelyeken a digitális jelek logikai értékeket vehetnek fel: 1 (igaz/magas, tipikusan 5 V) és 0 (hamis/alacsony, 0 V).
    - **Portok konfigurálása (`pinMode`)**: A `setup()` függvényben kell megadni az adatáramlás irányát.
        - `OUTPUT`: A láb kimenetként viselkedik, feszültséget tud kiadni (max. 40 mA, de 20 mA a javasolt terhelhetőség).
        - `INPUT`: Nagy impedanciás bemenet, feszültségszintet tud érzékelni.
        - `INPUT_PULLUP`: Bemenet, amely bekapcsolja a mikrovezérlő belső felhúzó ellenállását. Hatására a szabadon hagyott (vagy nyitott kapcsolójú) bemenet stabil logikai magas szintet érzékel, míg a gomb lenyomásakor logikai alacsony (negatív logika) jelenik meg rajta.
    - **Írás és Olvasás**: 
        - `digitalWrite(pin, state)`: A kimenet állapotának beállítása `HIGH` (5V) vagy `LOW` (0V) értékre. Alkalmazása például egy LED fel- és lekapcsolása. A folyamatok között a `delay(ms)` utasítással időzítéseket adhatunk meg (pl. LED villogtatása vagy közlekedési lámpa modellezése).
        - `digitalRead(pin)`: Bemenet állapotának lekérdezése (1 vagy 0 értékkel tér vissza). Segítségével nyomógombok, kapcsolók állapotát lehet beolvasni, és az `if` elágazásokkal döntéseket hozni. 

- **Soros vonali kommunikáció (UART)**
    - A soros kommunikáció során az információ bitenként, sorban egymás után továbbítódik az adó (TX) és a vevő (RX) között (szemben a párhuzamos adatátvitellel). A kommunikációhoz RS232, TTL vagy USB logikai szinteket is használhatunk.
    - **Az aszinkron adatátvitel jellemzői (UART)**: Az adó és a vevő saját órajelet használ, a szinkronizáció csak egy karakter idejére történik meg. Nincs külön órajel-vezeték, ezért mindkét félnél előre be kell állítani az azonos átviteli sebességet, azaz a *Baud Rate*-et (pl. 9600 bit/sec).
    - **Adatkeret (Frame)**: 
        1. *Start bit*: Mindig alacsony (0) jelszint, ez jelzi a vevőnek a kommunikáció kezdetét.
        2. *Adatbitek*: Maga a továbbított 8 bitnyi információ.
        3. *Paritás bit (opcionális)* és *Stop bit*: A kommunikáció végét jelző, magas szintű bit.
    - **Arduinós megvalósítás és oktatás**:
        - A `Serial.begin(9600);` paranccsal inicializáljuk az eszközt a `setup()`-ban.
        - A `Serial.print()` vagy `Serial.println()` függvényekkel karakterláncokat és számokat (változókat) küldhetünk a számítógépre, amelyek az Arduino IDE Soros Monitorán vagy Soros Plotterén jeleníthetők meg (nagyon hasznos hibakereséshez és szenzoradatok vizualizációjához).
        - Vételhez a `Serial.available()` (megnézi, van-e beérkező adat a pufferben) és a `Serial.read()` (beolvassa az adatot) függvényeket használjuk.

```mermaid
flowchart LR
    subgraph Arduino_TX [Adó / TX]
        A1[UART Küldő]
    end
    subgraph PC_Vevo [Vevő / RX]
        B1[UART Fogadó]
    end
    A1 -- "Aszinkron adatáramlás: IDLE -> Start bit(0) -> 8 Adatbit -> Stop bit(1)" --> B1
```

- **Analóg jelek mérése**
    - Az analóg jel mind az értelmezési tartományában, mind az értékkészletében folytonos fizikai mennyiség (pl. egy feszültségjel 0 V és 5 V között). 
    - A mikrovezérlő ezt önmagában nem képes értelmezni, így az analóg jelet egy **Analóg-Digitális Átalakító (ADC)** segítségével egy arányos, diszkrét digitális számmá kell konvertálni.
    - **Az ADC paraméterei az ATmega328P esetén**: 
        - 10-bites felbontás, azaz az analóg feszültséget $2^{10} = 1024$ darab intervallumra osztja.
        - Egy `analogRead(A0)` utasítás visszatérési értéke 0 (ami 0 V feszültséget jelent) és 1023 (ami az alapértelmezett 5 V referenciafeszültséget jelenti) közötti egész szám.
    - **Átszámítás képlete**: $x = \frac{U_t \cdot 1024}{U_{ref}}$, azaz ha a referenciafeszültség ($U_{ref}$) 5V, a bejövő feszültség ($U_t$) a konvertált adatból megkapható. Ha apróbb (0-1 V közötti) jeleket mérünk, szoftveresen az `analogReference(INTERNAL)` paranccsal átválthatunk az 1,1 V-os belső referenciára a nagyobb pontosság érdekében.
    - **Oktatási alkalmazások (Szenzorok)**:
        - Feszültségosztó kapcsolás használatával mérhetővé válik változó ellenállású alkatrészek, például potenciométerek (forgógombok), *LDR (fotoellenállás)* a környezeti fényerő mérésére, vagy *NTC termisztor* / TMP36 analóg szenzor a hőmérséklet mérésére. A mérések során gyakran skálázást is végzünk, hogy a nyers beolvasott adatot a megfelelő fizikai mennyiségben (pl. °C) tudjuk megmutatni a képernyőn.


## B3. tétel: A számítógép felépítésének, perifériák, háttértárak, mobil eszközök, digitalizáló eszközök, távmunka eszközei, hálózati eszközök ergonomikus és biztonságos használatának tanítása.

Forrás: NotebookLM, tankönyvek, érettségi tételsor

- **A számítógép felépítése és működési elveinek tanítása**
    - A tanulókkal a digitális eszközök felépítésének megismertetését a mindennapi tapasztalataikra (pl. okostelefon, tablet, asztali gép használatára) alapozva érdemes kezdeni.
    - Az alapvető működési elv: **adatbevitel $\rightarrow$ feldolgozás $\rightarrow$ adattárolás $\rightarrow$ adatkivitel**.
    - A mai számítógépek a **Neumann-elvek** alapján épülnek fel, melynek öt alapvető funkcionális egysége van: bemeneti egység, memória, aritmetikai egység, vezérlőegység és kimeneti egység.
    - **Fő részegységek**:
        - **CPU (Központi feldolgozóegység)**: A processzor végzi a számítási és logikai műveleteket (ALU), valamint irányítja a részegységek munkáját (Vezérlő egység - CU).
        - **Operatív tár (Memória)**: A futó programokat és adatokat tárolja. A **RAM** írható/olvasható, de áramszünet esetén tartalma elvész. A **ROM** csak olvasható, áramellátás nélkül is megőrzi az indításhoz (pl. BIOS) szükséges adatokat.
        - **Buszrendszer**: Az adatokat továbbító vezetékrendszer, amely összeköti a processzort, a memóriát és a perifériákat.

```mermaid
flowchart TD
    IN["Bemeneti egységek (Input) <br> pl. Billentyűzet, Egér"]
    OUT["Kimeneti egységek (Output) <br> pl. Monitor, Nyomtató"]
    CPU["Központi Feldolgozó Egység (CPU) <br> ALU + CU + Regiszterek"]
    MEM["Memória (RAM, ROM)"]
    HATT["Háttértárak (I/O) <br> pl. SSD, HDD, Felhő"]

    IN --> CPU
    CPU --> OUT
    CPU <--> MEM
    CPU <--> HATT
```

- **Perifériák és digitalizáló eszközök**
    - A perifériák tartják a kapcsolatot a felhasználóval és a külvilággal. Bemeneti (Input), kimeneti (Output) és ki/bemeneti (I/O) eszközökre osztjuk őket.
    - **Bemeneti eszközök**:
        - *Billentyűzet*: Szöveges adatok, karakterek bevitelére és programok vezérlésére szolgál. Oktatásakor fontos kitérni a nyelvhelyes (pl. magyar) kiosztásra és a funkcióbillentyűkre.
        - *Mutatóvezérlők*: Egér (optikai vagy mechanikus), laptopokon az érintőpárna (touchpad), pöcökegér (trackpoint) vagy a hanyattegér (trackball).
        - *Digitalizáló eszközök*: A fizikai valóságot alakítják digitális jellé. Szkenner (lapolvasó), mikrofon, webkamera, érintőképernyő, valamint a grafikus táblák.
    - **Kimeneti eszközök**:
        - *Monitor (Kijelző)*: Szabványos kimeneti eszköz. Fontos paramétere a képátló (inchben) és a felbontás (pl. Full HD: 1920x1080 pixel). Lehet LCD, LED, OLED, vagy akár e-papír.
        - *Nyomtatók*: Mátrix, tintasugaras, lézer és 3D nyomtatók.
    - *Oktatási módszer*: Játékos feladatokkal (pl. párosítás, kakukktojás keresése) érdemes gyakoroltatni, hogy melyik eszköz milyen célt szolgál és melyik kategóriába tartozik.

- **Háttértárak**
    - Mivel az operatív memória áramszünet esetén törlődik, a programok és állományok (fájlok) tartós megőrzésére háttértárakat használunk.
    - Típusok működési elv szerint:
        - **Mágneses**: HDD (merevlemez) – sávokra, szektorokra, cilinderekre osztva tárolja az adatot.
        - **Félvezető (Flash)**: SSD, pendrive, memóriakártya (SD) – mechanikus, mozgó alkatrész nélküliek, ezért gyorsabbak és mobilisabbak.
        - **Optikai**: CD, DVD, Blu-Ray.
    - *Oktatási szempont*: A diákoknak meg kell tanítani a **fájlkezelést** (mappák létrehozása, logikus elnevezések), az adatok mentését (Save), és a biztonsági mentések (Backup) fontosságát az adatvesztés elkerülése végett.

- **Mobil eszközök**
    - A mobil informatika eszközei (laptopok, tabletek, okostelefonok, e-book olvasók, okosórák) hordozhatóak, akkumulátorral és integrált perifériákkal (érintőképernyő) rendelkeznek.
    - Fontos hardveres kiegészítőik a **szenzorok**: beépített mozgásérzékelők (giroszkóp), gyorsulásmérők és GPS, amelyek lehetővé teszik a készülék elforgatásának érzékelését vagy a lépésszámlálást.
    - Operációs rendszereik (pl. Android, iOS) biztosítják az egyedi alkalmazások (applikációk) futtatását.

- **Távmunka és hálózati eszközök használata**
    - A hálózatok (LAN, WAN, Internet) lehetővé teszik az erőforrások (pl. nyomtatók, szerverek) közös használatát és a gyors adatátvitelt.
    - **Hálózati hardverek**: Hálózati adapterkártya, Wi-Fi antenna, router, switch (HUB).
    - **Távmunka (Home office) és online tanulás**: A hálózatok révén a munka és a tanulás bárhonnan elvégezhető. Kiemelt szerepe van a **felhőszolgáltatásoknak** (Google Drive, OneDrive), melyek nem a saját eszközön, hanem távoli szervereken tárolják az adatokat, és lehetővé teszik a dokumentumok egyidejű, csoportos online szerkesztését.

- **Ergonomikus számítógép-használat (Egészségvédelem)**
    - A számítógépes munkavégzés fizikai (szem-, gerinc-, nyak- és csuklópanaszok) és pszichés (stressz, szorongás) megterhelést okozhat.
    - A magyar jogszabályok (50/1999. EüM rendelet) értelmében a napi képernyő előtti munkavégzés **nem haladhatja meg a 6 órát**, és **óránként legalább 10 perces szünetet** kell tartani.
    - **Az ergonomikus munkakörnyezet kialakítása**:
        - *Monitor*: Az ablakra merőlegesen kell elhelyezni a tükröződés elkerülése végett. Felső széle szemmagasságban legyen.
        - *Bútorzat*: A szék magassága és támlája legyen állítható, a talp érjen a földre (vagy lábtámaszra). Az asztal mérete biztosítsa az eszközök kényelmes elrendezését.
        - *Billentyűzet és egér*: A billentyűzet előtt legyen 8-10 cm hely a csukló megtámasztására. Léteznek speciális, ergonómikus osztott billentyűzetek is.
    - *Oktatási szempont*: A diákokat meg kell tanítani a helyes testtartásra, a rendszeres testmozgás és az "eszközmentes / kütyümentes időszakok" fontosságára.

- **Biztonságos eszközhasználat (Fizikai és Adatbiztonság)**
    - **Fizikai biztonság**: Mivel az eszközök árammal működnek, tilos a szétszerelésük felnőtt felügyelete nélkül, továbbá óvni kell őket a folyadékoktól és a leejtéstől (tokok, védőfóliák használata).
    - **Adat- és kiberbiztonság**: 
        - Az illetéktelen hozzáférés megakadályozására **képernyőzárat**, jelszavakat vagy biometrikus azonosítást (ujjlenyomat) kell használni.
        - Fel kell hívni a tanulók figyelmét az internetes veszélyekre (vírusok, adathalászat), az álhírek felismerésére és a közösségi média tudatos használatára ("az interneten mindennek nyoma marad"). 
        - Védekezni vírusirtókkal, tűzfalakkal, valamint az ismeretlen eredetű adathordozók (pl. pendrive-ok) óvatos csatlakoztatásával lehet.

## B4. tétel: Számítógépek és mobil eszközök operációs rendszerei (használat, beállítások, segédprogramok), állományok típusai, szervezése, műveletei, felhőszolgáltatások igénybevétele, eszközökhöz és állományokhoz történő jogosulatlan hozzáférések és digitális kártevők elleni védekezés témakörök tanítása.

Forrás: NotebookLM, tankönyvek, érettségi tételsor

- **Számítógépek és mobil eszközök operációs rendszerei és segédprogramjaik tanítása**
    - **Az operációs rendszer (OS)** az a "fő" program, amely a számítógép bekapcsolásakor betöltődik, felügyeli a hardverek működését, és biztosítja a többi felhasználói program (böngésző, játék, szövegszerkesztő) futtatását.
    - **Típusok**: Asztali gépeken pl. Windows, Linux, macOS; mobileszközökön pl. Android, iOS.
    - **Mobileszközök specifikumai**: A mobil operációs rendszerek applikációkat futtatnak, melyeket gesztusokkal (koppintás, dupla koppintás, legyintés, kétujjas méretezés) lehet irányítani. Az alkalmazásokat ma már központi áruházakból (App Store, Google Play) telepítjük.
    - **Segédprogramok**: Nem nélkülözhetetlenek a gép működéséhez, de megkönnyítik a mindennapi munkát. Windows alatt ilyenek a Számológép, a Képmetsző (Snipping Tool, amellyel a képernyő egy részét rögzíthetjük), vagy a Paint és a Jegyzettömb.
    - *Oktatási szempont*: Érdemes a diákokkal összehasonlíttatni a telefonjukon és az asztali gépen futó rendszerek felépítését és beállításait. Fontos hangsúlyozni, hogy a mobileszközök is teljes értékű számítógépek.

- **Állományok (fájlok) típusai, szervezése, műveletei**
    - Az adatokat (szöveg, kép, hang) a háttértárakon állományokban, azaz fájlokban tároljuk, melyeket fájlkezelő programok (pl. Windows Intéző) segítségével érhetünk el.
    - **Állományok típusai és kiterjesztései**: 
        - Futtatható és rendszerfájlok (`.exe`, `.sys`).
        - Multimédiás fájlok: képek (`.jpg`, `.png`), hangok (`.mp3`), videók (`.mp4`).
        - Tömörített adatcsomagok (`.zip`, `.rar`).
    - **Könyvtárszerkezet**: Az állományok rendszerezésére mappákat (könyvtárakat) és almappákat használunk.
    - **Fájlműveletek**: Létrehozás, törlés, másolás, áthelyezés, átnevezés.
    - *Oktatási szempont*: A fájlkezelést a való élethez (pl. egy könyvtár polcrendszeréhez vagy iratrendezőkhöz) érdemes hasonlítani. Meg kell tanítani a diákoknak a logikus, beszédes fájlnévadást (pl. nevek, szóközök helyes használata, "víz_körforgása_szabo4b"), valamint az adatok mentésének helyes lépéseit.

- **Felhőszolgáltatások igénybevétele**
    - A felhőszolgáltatások (pl. Google Drive, Microsoft OneDrive, Dropbox, iCloud) lehetővé teszik az adatok online (távoli szervereken történő) tárolását és elérését bármilyen internetre kapcsolt eszközről.
    - **Funkciók**: 
        - Automatikus szinkronizálás az eszközök között (pl. a telefonnal lőtt fotó egyből megjelenik a PC-n).
        - Fájlok megosztása másokkal (beállítható olvasási vagy szerkesztési jog, esetleg időkorlát).
        - Egyidejű, közös online dokumentumszerkesztés (pl. Google Dokumentumok, Microsoft 365).
    - *Oktatási szempont*: A legjobb módszer a projektalapú csoportmunka, ahol a diákoknak egy közös online prezentációt (pl. Google Diák) kell létrehozniuk, és megosztaniuk egymással, valamint a pedagógussal.

- **Biztonság: Jogosulatlan hozzáférések elleni védekezés**
    - Mivel az eszközeinken (főleg az okostelefonokon) rengeteg személyes adatot tárolunk, elengedhetetlen ezek védelme a fizikai vagy hálózati behatolók ellen.
    - **Védekezési módok**:
        - *Képernyőzár és biometrikus azonosítás*: PIN-kód, feloldási minta, ujjlenyomat-olvasó vagy arcfelismerő.
        - *Erős jelszavak és Jelszókezelők*: A belépési adatok biztonságos, titkosított tárolása (pl. LastPass, iCloud Kulcskarika).
        - *Kétfaktoros hitelesítés (2FA)*: A jelszó megadása mellett egy egyszer használatos SMS-kód vagy telefonos jóváhagyás is szükséges a belépéshez.
        - *Eszköz nyomkövetése*: Elvesztés vagy lopás esetén a telefon távolról megkereshető, zárolható, adatai törölhetők.

- **Digitális kártevők és az ellenük való védekezés tanítása**
    - A kártékony szoftverek (malware-ek) célja az adatok megszerzése, törlése vagy zsarolás. Minden eszköz, még az okostelefonok és az Apple termékek is veszélyeztetettek.
    - **Főbb kártevőtípusok**:
        - *Vírusok és férgek*: Más fájlokhoz tapadva szaporodnak, vagy a hálózaton keresztül terjednek.
        - *Trójai faló*: Hasznos programnak álcázza magát, majd a háttérben kinyitja a gép "hátsó ajtaját" a támadóknak.
        - *Kémprogramok (Spyware)*: Személyes adatok, jelszavak és bankkártyaadatok észrevétlen ellopását végzik.
        - *Zsarolóvírusok és Botnetek (Zombihálózatok)*: Fájlokat titkosítanak váltságdíjért, vagy kéretlen levelek (spam) ezreit küldik szét a fertőzött gépről.
    - **Védekezés (oktatási fókuszok)**:
        - *Tudatos felhasználói magatartás*: Nem szabad ismeretlen forrásból programot letölteni, vagy gyanús e-mail csatolmányokat, adathalász (phishing) linkeket megnyitni. A pendrive-okat csatlakoztatáskor vírusellenőrzésnek kell alávetni.
        - *Szoftveres védelem*: Naprakész víruspajzs (antivírus program) és bekapcsolt tűzfal használata.
        - *Frissítések (Patch-ek)*: Az operációs rendszer és a programok biztonsági réseit a gyártók folyamatosan javítják, ezért a frissítéseket azonnal telepíteni kell.
        - *Biztonsági mentés (Backup)*: A zsarolóvírusok vagy hardverhibák okozta adatvesztés ellen a legbiztosabb védelem a rendszeres, külső adathordozóra vagy felhőbe történő biztonsági mentés.
    - *Oktatási szempont*: A diákokat szituációs játékokkal vagy képernyőfotókkal érdemes tesztelni, hogy felismerik-e a gyanús (adathalász) weboldalakat vagy a túl vonzó, de veszélyes hirdetéseket. Szintén tudatosítani kell bennük, hogy a jelszavaikat soha, még a "rendszergazdának" kiadó személyeknek se adják meg (social engineering elkerülése).

## B5. tétel: Az informatika, mint modellezés, mint emberek közötti kommunikációs eszköz, és mint virtuális valóság. Játékok virtuális terekben, interaktív médiák, virtuális világok a tanulásban, kutatásban. Az információs társadalom és az ember, informatikai intelligencia, informatikai kompetenciák, az informatikai tudás helye a társadalomban. Nevelési elvek az informatika órán, szocializációs szerep.

Forrás: tankönyek, érettségi tétel, NotebookLM

Íme az 5. tétel részletes, Markdown formátumú kidolgozása a megadott források alapján:

- **Az informatika, mint modellezés és virtuális valóság**
    - A számítógépek kiválóan alkalmasak valós folyamatok **modellezésére és szimulációjára**. Az oktatásban a szimulációs programok (animációkkal, hangeffektusokkal) segítenek olyan jelenségek megértésében és eljátszásában, mint például a víz körforgása, az állatok fejlődése vagy egy-egy bonyolult matematikai feladat.
    - A **virtuális valóság (VR) és a kiterjesztett valóság (AR)** forradalmasítja a tanulást és a kutatást. A kiterjesztett valóság során a valós térre digitális rétegeket (képeket, videókat, 3D modelleket) vetítünk.
    - **Játékok és interaktív médiák a tanulásban**: Az AR alkalmazások (pl. az Eddie alkalmazás vagy a WallaMe) segítségével a diákok a valós térben kereshetnek virtuális alakzatokat, vagy saját maguk is elhelyezhetnek virtuális tartalmakat. A múzeumokban idegenvezetőként is működhetnek, vagy történelmi eseményeket is megeleveníthetnek (pl. az IWalk alkalmazás, amely a holokauszt áldozatainak állít emléket).

- **Az informatika, mint emberek közötti kommunikációs eszköz**
    - A kommunikáció minden esetben egy jelrendszer (pl. nyelv) és egy csatorna segítségével történő információcserét, tájékoztatást jelent, melynek szereplői a forrás (adó) és a nyelő (vevő).
    - Az online kommunikációs eszközök (pl. Skype, Google Hangouts, Facebook) megjelenése átalakította az életvitelünket és a kapcsolattartási, ismerkedési szokásainkat. 
    - A **Web 2.0** forradalma elhozta az interaktivitást: a felhasználó már nemcsak passzív olvasója a világhálónak, hanem maga is tartalmat állít elő (kommentál, blogot ír, fájlokat, videókat oszt meg), ezáltal a világ bármely pontján élő, hasonló érdeklődésű emberekkel alkothat közösséget.

- **Az információs társadalom és az ember, informatikai kompetenciák**
    - Az **információs társadalomban** a telekommunikációs technológiák fejlődése miatt a tudáshoz és az információhoz sokkal gyorsabban és könnyebben férünk hozzá, mint korábban bármikor.
    - Ebben a társadalomban a legfontosabb érték az információ birtoklása és a folyamatos, élethosszig tartó tanulás.
    - **Informatikai kompetenciák és intelligencia**: Ahogy Teller Ede fogalmazott: „*Az olyan ember, aki nem ért a számítógéphez, a XXI. században analfabétának fog számítani.*”. Aki nem tud lépést tartani a technikai fejlődéssel és az új eszközökkel, az hátrányos helyzetbe kerül a munkaerőpiacon és a mindennapi életben is.
    - **Digitális állampolgárság**: A modern információs társadalom résztvevője a digitális állampolgár, aki rendelkezik azokkal a kompetenciákkal, amelyekkel hatékonyan és etikusan, az egyéni és közösségi jogokat tiszteletben tartva tud létezni az online térben.

- **A digitális identitás és a digitális lábnyom**
    - Az online tevékenységeink (keresések, posztok, regisztrációk) nyomot hagynak a hálózaton, amelyek hosszú idő után is visszakereshetők – ezt nevezzük **digitális lábnyomnak**.
    - Az internet megjelenésével létrejött a **virtuális profil** fogalma is, aminek egyik veszélye, hogy az online térben bárki kiadhatja magát másnak. Ezért tudatosan kell kezelnünk a feltöltött anyagainkat és a személyes adatainkat, vigyázva arra, hogy kivel mit osztunk meg.

- **Nevelési elvek az informatika órán, szocializációs szerep**
    - A digitális kultúra és az informatika oktatásának nem csupán az eszközök és programok használatának megtanítása a célja, hanem az, hogy a tanulókat felkészítse az e-világban való biztonságos és tudatos létezésre.
    - **Netikett és kommunikációs szabályok**: A diákoknak meg kell tanulniuk az online illemszabályokat. Például, hogy az interneten is ügyelni kell a nyelvhelyességre és az érthetőségre, vagy hogy a csupa nagybetűs írás kiabálásnak (zavaró, hibás kommunikációnak) számít. Szintén fontos szabály, hogy a diákok megtanulják, hogyan reagáljanak mások megosztásaira vagy a saját posztjaikra érkező kommentekre.
    - **Kritikus gondolkodás fejlesztése**: Mivel az internet nem egy ellenőrzött médium, a diákokat fel kell készíteni az álinformációk (hoaxok), adathalász kísérletek és hamis hírek (fake news) felismerésére és kritikus kezelésére.
    - **A virtuális és a valós élet egyensúlya**: A szocializáció része annak tudatosítása is, hogy a digitális eszközök használata során ne essünk túlzásokba. Az oktatásnak és a nevelésnek ösztönöznie kell az "eszközmentes időszakok" vagy "kütyümentes zónák" kialakítását, hogy maradjon idő a sportra, a hagyományos játékokra és a valódi, személyes emberi beszélgetésekre is.

## B6. tétel: Oktató- és oktatást segítő programok használata.

Forrás: Chatgpt

> A digitális pedagógia célja, hogy az információs és kommunikációs technológiák (IKT) segítségével hatékonyabbá, motiválóbbá és személyre szabottabbá tegye a tanulási folyamatot. Az oktató- és oktatást segítő programok támogatják a szemléltetést, az együttműködést, az értékelést, a differenciálást és a tanulók aktív részvételét.


- **IKT (Információs és Kommunikációs Technológia) eszközök az oktatásban**
    - Digitális eszközök, alkalmazások és hálózati szolgáltatások összessége.
    - Céljuk:
        - információközlés
        - együttműködés támogatása
        - tanulási folyamat segítése
        - értékelés automatizálása

    - **Legfontosabb IKT eszközök**
        - Számítógép, laptop
        - Tablet
        - Okostelefon
        - Projektor
        - Interaktív tábla
        - Dokumentumkamera
        - Internetkapcsolat
        - Felhőszolgáltatások

    - **Pedagógiai előnyök**
        - Motiváció növelése
        - Differenciálás támogatása
        - Azonnali visszacsatolás
        - Együttműködés fejlesztése
        - Digitális kompetencia fejlesztése


- **Szavazórendszerek az oktatásban**
    - Lehetővé teszik:
        - gyors visszajelzést
        - tudásszint mérését
        - vélemények összegyűjtését
        - játékos tanulást

    - Előnyök:
        - anonim válaszadás
        - azonnali kiértékelés
        - statisztikák készítése
        - nagy létszámú csoportok kezelése



- **Kahoot használata**
    - Játékos online kvízrendszer.
    - Webes és mobil eszközökről is használható.

    - Főbb jellemzői
        - Versenyalapú működés
        - Időre válaszolható kérdések
        - Pontszámítás
        - Ranglista
        - Színes, motiváló felület

    - Kérdéstípusok
        - Feleletválasztós
        - Több helyes válasz
        - Igaz-hamis
        - Kép alapú kérdések
        - Sorbarendezés

    - Kérdés szerkesztése
        1. Új Kahoot létrehozása
        2. Kérdéstípus kiválasztása
        3. Kérdés szövegének megadása
        4. Válaszlehetőségek megadása
        5. Helyes válasz kijelölése
        6. Időkorlát beállítása
        7. Kép vagy videó hozzáadása

    - Pedagógiai alkalmazás
        - Órai ismétlés
        - Számonkérés
        - Bevezető motiváció
        - Versenyek

- Socrative: Kahoothoz hasonló


- **Az interaktív tábla használata**
    - Érintésérzékeny megjelenítő eszköz.
    - A számítógép és projektor funkcióit egyesíti.

    - Lehetőségei
        - Kézírás
        - Rajzolás
        - Objektumok mozgatása
        - Multimédiás tartalmak kezelése
        - Internetes források megjelenítése

    - Előnyei

        - Interaktivitás
        - Szemléletesség
        - Tanulói aktivitás növelése
        - Digitális jegyzetek mentése


- **LearningApps és tankockák készítése**
    - A LearningApps egy webes oktatási platform.
    - Interaktív tanulási objektumokat („tankockákat”) készíthetünk vele.
    - Tankocka
        - Kis méretű, önálló oktatási egység.
        - Egy konkrét készség vagy ismeret gyakorlását támogatja.
        - Típusai
            - Párosítás
            - Csoportosítás
            - Idővonal
            - Keresztrejtvény
            - Memóriajáték
            - Hiányos szöveg
            - Kvíz

    - Készítés lépései
        1. Sablon kiválasztása
        2. Tartalom feltöltése
        3. Ellenőrzés
        4. Mentés
        5. Megosztás linkkel vagy beágyazással
    - Előnyei
        - Egyszerű használat
        - Mobilon is működik
        - Azonnali visszajelzés
        - LMS rendszerekbe beágyazható

- **Interaktív tartalmak az interneten**
    - Olyan digitális tananyagok, amelyek aktív felhasználói részvételt igényelnek.
    - Típusai
        - Animációk
        - Szimulációk
        - Virtuális laborok
        - Interaktív térképek
        - Online tesztek
        - Oktatóvideók

    - Előnyei
        - Aktív tanulás
        - Azonnali visszacsatolás
        - Egyéni tempó
        - Motiváció növelése


- **Elektronikus tananyagok**
    - Digitális formában tárolt és terjesztett tananyagok.
    - Formái
        - PDF dokumentumok
        - E-bookok
        - Videók
        - Interaktív tananyagok
        - LMS kurzusok
    - Előnyei
        - Folyamatos frissíthetőség
        - Egyszerű terjesztés
        - Multimédiás elemek használata
        - Távoli hozzáférés

- **Számítógéppel segített tanulás (CAI)**
    - **CAI (Computer Assisted Instruction)**
    - A számítógép a tanítási-tanulási folyamat aktív résztvevője.
    - Típusai
        - Oktatóprogramok
        - Gyakorlóprogramok
        - Szimulációk
        - Tesztelő rendszerek
        - Oktató játékok

    - Előnyei
        - Személyre szabhatóság
        - Adaptivitás
        - Azonnali értékelés
        - Önálló tanulás támogatása

- **Online alkalmazások és eszközök**

    - Szemléltető funkciójú alkalmazások
        - Infografika és poszter készítés
            - Canva
            - Easel.ly
            - Felhasználás:
                - plakátok
                - tananyag-összefoglalók
                - projektbemutatók

        - Szófelhők
            - WordArt
            - Tagxedo
            - Tagul
            - Felhasználás:
                - kulcsszavak kiemelése
                - szövegelemzés
                - fogalmi összefoglalás

        - Gondolattérképek
            - MindMeister
            - Coggle
            - Popplet
            - Bubbl.us
            - Canva

            - Felhasználás:
                - rendszerezés
                - projekttervezés
                - tananyagvázlat

        - Digitális faliújságok

            - Padlet
            - Linoit

            - Felhasználás:
                - ötletgyűjtés
                - csoportmunka
                - projektmunka

        - Idővonalak

            - TimeToast
            - Dipity

            - Felhasználás:
                - projektütemezés

        - Oklevél- és pecsétkészítők

            - Canva
            - Certificate Magic
            - 123Certificates

            - Felhasználás:
                - jutalmazás
                - gamifikáció

- **Tudásmegosztó platformok**
    - Realika
    - TanárBlog
    - Videotanár
    - Zanza TV
    - Sulinet Tudásbázis
    - MozaWeb
    - NKP (Nemzeti Köznevelési Portál)
    - TopMarks
    - Céljuk
        - tananyagmegosztás
        - digitális tanulás támogatása
        - pedagógusok szakmai együttműködése


- **Mérés, értékelés és kvízek**

    - Tesztkészítő rendszerek
        - Redmenta
        - Google Űrlapok
        - TestCreator
        - eDia

    - Kvízrendszerek
        - Quizlet
        - WordWall
        - FlipQuiz
        - OkosDoboz

    - Szavazás és szervezés
        - Mentimeter
        - Doodle
        - TeamUP

    - Sorsolás
        - Wheel Decide

    - Előnyök

        - automatikus javítás
        - statisztikák
        - gyors visszajelzés
        - differenciált értékelés



- **Gamifikációs eszközök**
    - A gamifikáció játékmechanizmusok oktatási alkalmazása.
    - Eszközök
        - ClassDojo
        - ClassCraft
        - ClassBadges

    - Alkalmazott elemek
        - pontok
        - jelvények
        - szintek
        - küldetések
        - ranglisták

    - Előnyei
        - motiváció növelése
        - aktív részvétel
        - közösségépítés
        - kitartás fejlesztése

- **Prezentáció**
    - PowerPoint
    - Canva
    - Prezi
    - Mentimeter
    - Pedagógiai célok
        - kreativitás fejlesztése
        - kommunikációs készségek fejlesztése
        - projektalapú tanulás támogatása

- **Online tanulási keretrendszerek (LMS)**

    - **LMS (Learning Management System)**:
        - Tananyagok kezelésére, tanulók nyomon követésére és kommunikációra szolgáló rendszer.

    - Főbb rendszerek
        - Google Classroom
        - Moodle
        - Microsoft Teams
        - CooSpace
        - CourseGarden

    - Fő funkciók

        - tananyagok megosztása
        - feladatok kiadása
        - beadandók kezelése
        - tesztírás
        - értékelés
        - kommunikáció

```mermaid
flowchart LR
    T[Tanár]

    LMS[LMS rendszer]

    D[Diák]

    T --> LMS
    LMS --> D
    D --> LMS
    LMS --> T

    LMS --> A[Tananyagok]
    LMS --> F[Feladatok]
    LMS --> E[Értékelés]
    LMS --> K[Kommunikáció]
```

## B7. tétel: Grafikai és multimédiai alkalmazások tanítása.

Forrás: egyetemi jegyzet, tankönyv, NotebookLM

- **A multimédia fogalma és oktatási jelentősége**
    - A multimédia kettő vagy több média (szöveg, kép, hang, animáció, videó) kombinációját jelenti, amelyeket egységbe rendezve, egyetlen felületen vagy számítógépes programmal manipulálunk.
    - Jellemzője, hogy gyakran **interaktív**, így a befogadó maga irányíthatja a tartalom felfedezését és a tanulás ütemét.
    - Az oktatásban a multimédiás eszközök (animációk, hangeffektusok) segítik az összetett folyamatok szemléltetését és szimulációját, ezáltal növelik a tanulás hatékonyságát.

- **Képszerkesztés tanítása: Pixelgrafika**
    - **Alapfogalmak**: A pixelgrafikus (raszteres) képek színes képpontok (pixelek) mátrixából épülnek fel. A diákoknak meg kell érteniük a felbontás (megapixel), a képarány (pl. 16:9) és az alapvető színkódolás fogalmait. Nagyításkor a kép minősége romlik.
    - **Formátumok**: Gyakori kiterjesztések a tömörítetlen BMP, a veszteségesen tömörített fotókhoz használt JPG, valamint a veszteségmentes, átlátszóságot (alfa-csatornát) is támogató PNG és GIF.
    - **Oktatott szoftverek**: Alsó tagozaton az egyszerűbb rajzolóprogramok (Paint, Paint.NET). Később összetettebb, rétegkezelést és szűrőket is támogató szoftverek, mint a GIMP, PhotoScape, vagy a professzionális Adobe Photoshop.
    - **Gyakorlati műveletek**: Kijelölések készítése, alakzatok rajzolása, kivágás, méretezés, forgatás, tükrözés, valamint képek színvilágának módosítása és effektek (szűrők) alkalmazása.
    - **Mobilalkalmazások**: A tanulók okostelefonjain is végezhető képszerkesztés, például a Snapseed alkalmazással.

- **Képszerkesztés tanítása: Vektorgrafika**
    - **Alapfogalmak**: A vektorgrafika során a képet nem képpontok, hanem matematikai úton leírt alakzatok és geometriai elemek alkotják, így a kép **minőségromlás nélkül, tetszőlegesen nagyítható**.
    - **Szoftverek**: Integrált eszközök (Word, PowerPoint alakzatok), illetve dedikált ingyenes szerkesztők, mint az **Inkscape**, vagy webalapú alkalmazások (Boxy SVG, Vectr, Pen Tool SVG). Professzionális megfelelőik a CorelDraw vagy az Adobe Illustrator.
    - **Kódolás és formátum**: A nyílt szabványú **SVG** formátum, amely XML-alapú szöveges kódként írja le az alakzatok tulajdonságait (szín, körvonal, koordináták), így akár szövegszerkesztővel is módosítható.

- **Prezentációkészítés, mint digitális történetmesélés**
    - A multimédia alkotásának egyik első lépése a tanulóknál a digitális mesekönyvek, bemutatók készítése. A diákok megtanulják, hogyan foglaljanak össze egy témát lényegretörő szöveggel és megfelelő képekkel.
    - **Szoftverek**: Microsoft PowerPoint, LibreOffice Impress, Google Slides.
    - **Műveletek**: Diák elrendezésének beállítása (cím, szöveg, kép), objektumok beszúrása. A bemutató dinamikájának növelése a diák közötti **áttűnések** (lapozási effektek) és az egyes elemek (szövegek, alakzatok) **animálásával** (beúszás, pattogás). Szabály: el kell kerülni a túlzsúfoltságot és a túlzott animációt (legfeljebb 2-3 effektus).

```mermaid
flowchart TD
    MM["Grafikai és Multimédiás alkalmazások"]
    P["Pixelgrafika"]
    V["Vektorgrafika"]
    H["Hangszerkesztés"]
    VID["Videószerkesztés"]
    3D["3D Modellezés / Haladó grafika"]

    MM --> P
    MM --> V
    MM --> H
    MM --> VID
    MM --> 3D

    P --> P1["GIMP, Paint, Snapseed"]
    V --> V1["Inkscape, Illustrator, SVG"]
    H --> H1["Audacity"]
    VID --> VID1["DaVinci Resolve, OpenShot, Filmora"]
    3D --> 3D1["Blender, SketchUp, OpenCV"]
```

- **Hangszerkesztés és Videókészítés**
    - **Hang**: A tanulók rögzíthetik a hangjukat (pl. okostelefonnal vagy mikrofonnal), és szoftverekkel (pl. **Audacity**) vághatják, effektezhetik a hangfájlokat (.mp3, .wav).
    - **Videó**: A videószerkesztő programok (pl. OpenShot, Filmora, Movie Maker, vagy az ingyenesen is elérhető, professzionális **DaVinci Resolve**) segítségével a felvett nyersanyag megvágható. A diákok megtanulják a klipek összefűzését, a lejátszás gyorsítását/lassítását, vizuális effektek (VFX), feliratok és hangsávok hozzáadását (kompozitálás, utómunka).

- **Haladó grafika: 3D modellezés és Programozott vizualizáció**
    - A térbeli alakzatok létrehozása, a fények, árnyékok beállítása, és a renderelés kiválóan tanítható a **Blender** vagy a SketchUp szoftverekkel.
    - **3D nyomtatás**: A digitális tervek műanyag tárgyakként (makettek) való kinyomtatása.
    - **Számítógépes grafika és képfeldolgozás**: Felsőoktatásban vagy szakkörökön a Python, Matplotlib, OpenCV (objektumdetekció, gesztusfelismerés) és a webalapú ThreeJS segítségével a grafika programozása is tanítható.

- **Jogi vonatkozások és etikus felhasználás**
    - A multimédiás tartalmak készítése során kiemelten kell oktatni a **szerzői jogokat**. A tanulóknak tudniuk kell, hogy nem tölthetnek le és használhatnak fel mindent szabadon az internetről. Meg kell tanulniuk az ingyenes képgyűjtemények használatát és a források pontos megjelölését.
    - Fel kell hívni a figyelmet a multimédia manipulatív lehetőségeire (pl. deepfake, álhírek), a személyes adatok védelmére és a digitális lábnyom fontosságára.

## B8. tétel: Algoritmizálás és problémamegoldás tanítása.

Forrás: NotebookLM, Cholló jegyzet, tankönyv

**Az algoritmizálás és problémamegoldás tanításának célja és jelentősége**
- A programozás tanítása az informatika oktatásának egyik legfontosabb területe. Ahogy Steve Jobs fogalmazott: „Azt gondolom, hogy mindenkinek meg kell tanulni számítógépet programozni, mert az megtanít gondolkodni”.
- A programozás alapvetően két részre bontható: az algoritmizálásra (a probléma megoldásának logikai lépéseire) és a szintaktikára (az adott programozási nyelv nyelvtani szabályaira). 
- Az oktatás fő célja nem egy konkrét nyelv szintaktikájának bemagoltatása, hanem az **algoritmikus gondolkodásmód** (egyfajta problémamegoldó kompetencia) kialakítása, hiszen az algoritmusok logikája a nyelvek között ugyanaz marad.

**Programozástanítási stratégiák**
A programozás tanítására többféle módszertani stratégia létezik, melyeket a tanulók korától és a tananyag céljától függően tudatosan kell megválasztani:
1. **Feladattípus-orientált módszer**: Egy konkrét problémakörből (pl. matematikai feladatok, teknőcgrafika, robotika, játékkészítés) indul ki. Az új programozási fogalmakat (pl. ciklusok) akkor vezeti be, amikor a konkrét feladat megoldásához szükség van rájuk. Kifejezetten ajánlott az általános iskolás korosztály számára.
2. **Nyelvorientált módszer**: A cél egy működőképes program előállítása egy adott nyelven, és ezen keresztül tanítja az algoritmizálást. Veszélye, hogy a diákokban nyelvfüggő (szintaktikai) ismeretek rögzülnek általános algoritmikus fogalmak helyett, így később nehezebben tanulnak meg egy új nyelvet.
3. **Mintapélda alapján történő tanítás**: A diákok kész kódokat, mintapéldákat kapnak, és az új feladatokat ezek módosításával (kísérletezéssel) oldják meg. Bár a kísérletezés élvezetes, ez a módszer háttérbe szorítja a tudatos tervezést.
4. **Hardverorientált (alulról építkező) módszer**: A processzor működésétől és a gépi kódtól/assemblytől halad a magas szintű nyelvek felé. Bár logikus felépítésű, a közoktatásban nem ajánlott, mert elavult és azt sugallja, hogy az algoritmizálás csak a szakemberek kiváltsága.
5. **Algoritmusorientált módszer (A leginkább ajánlott)**: Az algoritmus megtervezését és megértését teszi a középpontba, függetlenül a programozási nyelvtől. Lépései:
    - Programozási tételek (típusalgoritmusok) megismerése.
    - Konkrét feladat algoritmusának megfogalmazása.
    - Az algoritmus informális végrehajtása (tesztelése fejben vagy papíron).
    - Az algoritmus kódolása a választott nyelven.
    - Tesztelés és hatékonyságvizsgálat.

**Az algoritmizálás alapozása alsóbb évfolyamokon**
- A legkisebbeknél az algoritmus fogalmát a hétköznapi cselekvéseken keresztül lehet bevezetni (pl. egy recept, szörpkészítés vagy egy bűvészmutatvány lépései). A gyerekek megtapasztalják, hogy a lépések sorrendje kötött, és egyetlen lépés sem maradhat ki.
- **Robotika és kódolás alapjai**: A padlórobotok (pl. Bee-Bot) vagy a képernyőn futó szimulációk (pl. Code.org, Lightbot) irányítása kiváló eszköz. A tanulók piktogramos utasításokkal, egyfajta "kirakós" blokkokkal (például menj előre, fordulj balra) vezérlik a figurákat, és közben észrevétlenül sajátítják el a vezérlési szerkezeteket. 
- **Blokkalapú programozás**: Később a Scratch, a MakeCode vagy a Kodu felületein készíthetnek saját játékokat vagy animációkat. A vizuális blokkprogramozás nagy előnye, hogy kiküszöböli a gépelési és szintaktikai hibákat, így a tanuló a logikára koncentrálhat.

**Áttérés a szöveges programozásra és az algoritmusleíró eszközök**
- Bár a blokkalapú programozás megkönnyíti a kezdést, a haladó szintű feladatokhoz és a saját adatszerkezetek kezeléséhez elengedhetetlen az áttérés a szöveges kódolásra (pl. Python, JavaScript, C++). Az átmenetet segítik az olyan felületek, mint a MakeCode, ahol a blokkok egy kattintással JavaScript kóddá alakíthatók.
- A programkód megírása előtt a logikát meg kell tervezni. Ehhez két fő **algoritmusleíró eszközt** használunk:
    - **Folyamatábra**: Szabványos geometriai alakzatokkal (téglalap, rombusz) és nyilakkal ábrázolja a program futásának irányát.
    - **Mondatszerű leírás (Pszeudokód)**: Szöveges, a természetes nyelvhez közel álló, de kötött szabályrendszerű leírás (pl. "ha ... akkor ... különben").
- A **Flowgorithm** nevű oktatási szoftver kiváló híd a folyamatábrák és a kódolás között. A diákok megrajzolják a folyamatábrát, a program pedig képes azt vizuálisan (akár lépésenként) lefuttatni, miközben a tanulók egy figyelőablakban követhetik a változók értékének alakulását. A Flowgorithm a megrajzolt ábrából automatikusan generál forráskódot számos népszerű nyelven (pl. Python, C++), ami hatalmas segítség a szintaxis elsajátításában.

```mermaid
flowchart TD
    A[Probléma felvetése] --> B[Algoritmus tervezése <br/> Folyamatábra vagy Mondatszerű leírás]
    B --> C[Száraz teszt / Lépésenkénti végrehajtás <br/> Változók követése]
    C --> D[Kódolás <br/> Szöveges programozási nyelven pl. Python]
    D --> E[Tesztelés futtatással <br/> Szélsőséges bemeneti adatokkal]
    E --> F[Hatékonyságvizsgálat / Hibajavítás]
```

**Vezérlési szerkezetek és a változók tanítása**
- **Változók és típusok**: A programozás alapja az adatok tárolása. A tanulóknak meg kell érteniük a deklaráció fontosságát és az adattípusokat (egész szám, valós szám, logikai/boolean, szöveg/string, tömbök). Kiemelendő, hogy az értékadás (pl. `x = x + 1`) nem egy matematikai egyenlet, hanem a változó értékének felülírása a jobb oldalon lévő kifejezés eredményével.
- **Szekvencia**: Az utasítások egyszerű, egymás utáni végrehajtása.
- **Elágazások (Szelekció)**: Ha egy feladatban döntést kell hozni, feltételeket (logikai kifejezéseket) fogalmazunk meg (pl. `ha életkor < 14, akkor...`). A feltételekhez relációs jeleket (`<, >, ==, !=`) és logikai operátorokat (`és, vagy, nem`) használunk. Tipikus feladat: *Egy szám abszolútértékének meghatározása*, vagy annak eldöntése, hogy *három szakaszból szerkeszthető-e háromszög*.
- **Ciklusok (Ismétlések)**: Olyan utasítások, amelyeket többször is végre kell hajtani.
    - *Hátultesztelő ciklus*: A ciklusmag legalább egyszer biztosan lefut, a feltételvizsgálat a végén történik. Jól alkalmazható ellenőrzött beolvasásra (pl. addig kérjük be a számot, amíg az nem pozitív).
    - *Elöltesztelő ciklus*: Először vizsgálja a feltételt, a futás csak akkor kezdődik meg, ha az igaz. Klasszikus feladat az *Euklideszi algoritmus* (két szám legnagyobb közös osztójának megkeresése ismételt maradékos osztással).
    - *Számlálós (for) ciklus*: Akkor használjuk, ha előre tudjuk, hányszor kell lefutnia az ismétlésnek.

**Típusalgoritmusok (Programozási tételek) a köznevelésben**
A problémamegoldás során a feladatok gyakran visszavezethetők jól ismert sémákra, úgynevezett típusalgoritmusokra. Ezek megértése és alkalmazása az oktatás egyik fő célja:
- **Sorozatszámítás (Összegzés és Átlagolás)**: Egy adatsor elemeinek összeadása, pl. "Mennyit keresett a taxis a héten?" vagy egy tömbben lévő számok átlagának kiszámítása.
- **Eldöntés**: Egy adott tulajdonságú elem keresése. A hatékonyságvizsgálat itt lép be: a ciklust nem kell végigfuttatni a teljes listán, ha már megtaláltuk a keresett elemet (pl. "Volt-e olyan fuvar, ahol 5 piculát kapott?").
- **Kiválasztás**: Tudjuk, hogy az elem benne van a listában, a kérdés csak az, hogy hol (melyik indexen).
- **Keresés**: Az eldöntés és a kiválasztás egybeépítése.
- **Maximum/Minimum kiválasztás**: A lista legkisebb vagy legnagyobb elemének (és annak helyének) megkeresése, pl. "Melyik volt a legmagasabb hőmérséklet a héten?". Ebből vezethető le a *minimumkiválasztásos rendezés* is.
- **Kiválogatás / Szétválogatás**: A bizonyos feltételnek megfelelő elemek kigyűjtése egy új adatszerkezetbe.

**Hibajavítás (Debugging) és Tesztelés**
Az algoritmizálás tanításának szerves része a hibák kezelése. A diákokat meg kell tanítani arra, hogy a szintaktikai hibaüzenetektől nem megijedni kell, hanem elolvasni és értelmezni azokat. Szintén kritikus a szemantikai (logikai) hibák kiszűrése teszteléssel: a programot nemcsak az általános esetekre, hanem **szélsőséges bemeneti értékekre** (pl. negatív számok, nulla) is ki kell próbálni, és ellenőrizni, hogy az eredmény helyes-e. A "száraz teszt", vagyis az algoritmus lépésenkénti végrehajtása és a változók értékeinek (Változók figyelése ablak) manuális követése elengedhetetlen a helyes problémamegoldó képesség kialakulásához.

## B9. tétel: A programozás eszközeinek tanítása.

A programozás oktatásának alapvető célja nem csupán a kódolás puszta megtanítása, hanem az **algoritmikus gondolkodásmód** és a problémamegoldó képesség kialakítása. A programozás lényegében két fő részre bontható: magára az algoritmizálásra (amely nyelvektől független, stabil logikai alap) és a szintaktikára (az adott programozási nyelv egyedi nyelvtani szabályaira). Az oktatás során ezen képességek átadásához számos eszköz és módszer áll a pedagógusok rendelkezésére.

**Programozástanítási stratégiák**
Az alkalmazott eszközök és módszerek kiválasztása nagyban függ a célcsoporttól (életkor, előképzettség) és a tananyag konkrét céljától. Az oktatásban öt fő stratégiát különböztetünk meg:
*   **Feladattípus-orientált módszer**: Az új ismereteket egy adott, a diákok számára érdekes terület feladatain keresztül (pl. matematikai problémák, teknőcgrafika, robotika, animáció- vagy játékkészítés) vezeti be és azonnal alkalmazza.
*   **Nyelvorientált módszer**: Fő célja egy működőképes program előállítása egy konkrét programozási nyelven. Veszélye, hogy a diákokban a nyelvfüggő ismeretek rögzülnek általános algoritmikus fogalmak helyett, így a későbbiekben nehezebb lesz számukra egy új nyelv elsajátítása.
*   **Mintapélda alapján történő tanítás**: A tanulók kész algoritmusokat, programkódokat kapnak, és kísérletezéssel, ezek módosításával oldanak meg új feladatokat. Hátránya, hogy a kísérletező szerep háttérbe szoríthatja a tudatos, tervező programozás tanulását.
*   **Hardverorientált módszer**: Alulról, a processzor működésétől és a gépi kódtól (assembly) építkezik a magas szintű nyelvek felé. Ez a módszer a közoktatásban ma már elavultnak számít, mert azt sugallhatja, hogy a programozás csak a szakemberek kiváltsága.
*   **Algoritmusorientált módszer (A leginkább ajánlott)**: Magát az algoritmus megtervezését és megértését teszi a programozási folyamat középpontjába, a programnyelv nem játszik elsődleges szerepet. Lépései a programozási tételek megismerésétől a konkrét feladat tervezésén át a kódolásig és a hatékonyságvizsgálatig tartanak.

**Az első programozási nyelv és a játékos környezetek**
A kezdeti lépéseknél kritikus az "első nyelv" megválasztása. Az ideális oktatási nyelvvel szembeni **elvárások**: legyen **anyanyelvi** (az utasítások és a súgó is a tanuló anyanyelvén szólaljon meg), rendelkezzen kevés nyelvi szabállyal, alkalmazzon egyszerű struktúrákat, valamint a létrejövő programok és az esetleges hibajelenségek is legyenek **látványosak**, hogy a hibázás is élmény maradjon. 

Az alapozáshoz a legkiválóbb eszközök a **játékos alkalmazások és blokkalapú környezetek**:
*   **Kezdő vizuális platformok**: A *Code.org* vagy a *Lightbot* segítségével a legkisebbek piktogramos utasításokkal, ismert mesehősök (pl. Elsa, Minecraft karakterek) irányításával sajátíthatják el a szekvencia, az elágazás és a ciklus alapjait.
*   **Blokkalapú nyelvek**: A *Scratch*, a *Logo*, a *CS First* vagy a *micro:bit* környezetei. A blokkok (utasítások), pont mint egy "kirakós" elemei, csak a logikailag helyes módon illeszkednek egymáshoz, így a szintaktikai hibák teljesen elkerülhetők.
*   **Játékosított, haladó felületek**: Olyan platformok, mint a *Kodu*, a *CodeCombat*, a *CodinGame* vagy a *Codewars*, ahol a programozás tanulása egy játékon belüli küldetéssorozat, és a diákok akár versenyezhetnek is a legrövidebb vagy leggyorsabb kód megírásában.

**Áttérés a szöveges kódolásra és az algoritmusleíró eszközök**
Bár a blokkalapú környezetek megkönnyítik a kezdést, a haladó szintű programozáshoz elengedhetetlen a formális, szöveges nyelvekre (pl. Python, JavaScript, C++) való áttérés. Ezt az átmenetet rendkívül hatékonyan támogatják bizonyos eszközök:
*   **Kettős felületek**: A *micro:bit MakeCode* szerkesztőjében a diákok a felületen egyetlen kattintással válthatnak a vizuális blokkok és a generált JavaScript kód között, így közvetlenül megfigyelhetik a kettő kapcsolatát.
*   **Flowgorithm**: Ez egy ingyenes, magyar nyelvre is átállítható program, amely a **folyamatábra (flowchart)** és az **algoritmus** szavak összevonásából kapta a nevét. Nem kötődik egyetlen konkrét programozási nyelvhez sem, így segít a korábban megszerzett tudás rendszerezésében és az algoritmikus gondolkodásmód fejlesztésében.
    *   *Módszertani előnyei*: A felületen a diákok grafikus alakzatokkal építik fel a logikát. Az elkészített algoritmus egyben, vagy **lépésenként is futtatható**.
    *   A **Változók figyelése** ablakban a tanulók végigkövethetik minden változó aktuális értékét a futás során, ami segít az olyan nehezen emészthető koncepciók megértésében, mint az `x = x + 1` értékadás.
    *   A program legnagyobb ereje az áttérés támogatásában rejlik: a megrajzolt folyamatábrából **automatikusan képes forráskódot generálni** számos népszerű nyelven (Python, C++, Java stb.). Ez a funkció (a kódok egymás melletti megjelenítése és színezése) óriási segítség a szintaxis elsajátításában.

**Elvárások a második nyelv felé**
Amikor az oktatás rátér egy komolyabb (például objektumorientált) második nyelvre, az alkalmazott eszközöknek és módszereknek már szigorúbb követelményeknek kell megfelelniük. Megjelenik a szabályos programstruktúrák és eljárások használatának igénye, az **adatabsztrakció** (a típusok és adatszerkezetek, pl. listák, szótárak definiálása), valamint az **algoritmikus absztrakció** (paraméterátadás, függvények alkalmazása az objektumok belsejében).

**További digitális környezetek az oktatásban**
A kódolás technikai hátterét ma már nemcsak telepített szoftverek biztosítják:
*   **Online fejlesztői környezetek**: A webalapú felületek (pl. *replit.com, ideone.com, onlinegdb.com, jsfiddle.net, w3schools.com*) lehetővé teszik, hogy a diákok bármilyen gépről, telepítés nélkül írjanak és teszteljenek kódokat.
*   **Programkód vizualizálók**: Olyan webes eszközök, mint a *PlayVisualizerC.js, PLIVET* vagy a *Jeliot*, amelyek egy-egy Java, Python vagy C program memóriakezelését és végrehajtását lépésről lépésre, vizuálisan szemléltetik a tanulóknak.
*   **MOOC-ok (Massive Open Online Courses)**: Az érdeklődő diákok tudásának elmélyítését ingyenes, globális oktatási platformok is segítik, mint például a *Khan Academy, Coursera, Udemy* vagy a *Codecademy*.

## B10. tétel: Szövegszerkesztés és bemutatókészítés tanítása.

A megadott források alapján a „Szövegszerkesztés és bemutatókészítés tanítása” tétel kidolgozása a következőképpen építhető fel, különös tekintettel a fogalmakra és a módszertani (oktatási) szempontokra:

- **A szövegszerkesztés alapjai és megközelítései**
    - A szövegszerkesztés célja strukturált, jól formázott dokumentumok létrehozása. 
    - **WYSIWYG elv ("What You See Is What You Get")**: A szerkesztőben látott megjelenés megegyezik a nyomtatott végeredménnyel (pl. Microsoft Word, LibreOffice Writer, Google Dokumentumok). Előnye a könnyű használat, hátránya, hogy nagy dokumentumoknál nehezebb lehet az automatizálás.
    - **Jelölőnyelvek**: 
        - *Markdown*: Ember által jól olvasható, egyszerű jelölőnyelv, amely könnyen konvertálható.
        - *LaTeX*: Tudományos publikációk, szakdolgozatok és képletek készítéséhez ideális. Kiváló tipográfiát és automatizált hivatkozáskezelést biztosít, de meredekebb a tanulási görbéje, és a kód lefordítása szükséges a dokumentum megtekintéséhez.

- **A szövegszerkesztés tanításának lépései és szabályai**
    - **A gépelés alapelvei (Alsóbb évfolyamok és alapozás)**: A tanulóknak elsőként a helyes szövegbevitelt kell elsajátítaniuk, anélkül, hogy a formázással foglalkoznának. A legfontosabb alapszabály: indokolatlanul ne használják a szóköz és az Enter gombokat. Az Entert csak a bekezdések végén szabad lenyomni (a sorok tördelését a programra kell bízni), a szavak közé pedig szigorúan csak egyetlen szóközt szabad tenni (igazításra nem használható).
    - **Hibajavítás**: A diákoknak meg kell tanítani a nem nyomtatható karakterek (bekezdésjelek, szóközök) megjelenítését, és a „Csere” funkció használatát, amivel a szabálytalan (például ismétlődő szóközökkel vagy Enterekkel teli) nyers szövegeket automatikusan javíthatják.
    - **Formázási szintek**: 
        - *Karakterformázás*: Betűtípus, méret, szín, félkövér, dőlt stb..
        - *Bekezdésformázás*: Igazítás (pl. sorkizárt, középre zárt), behúzások, sortávolság.
        - *Oldalformázás*: Margók, tájolás, fejléc és lábléc.
    - **Stílusok és automatizálás (Haladó szint)**: Felső tagozaton és középiskolában át kell térni a stílusok (pl. Címsor 1, Címsor 2, Normál szöveg) használatára. A stílusok biztosítják az egységes megjelenést, a gyors módosíthatóságot, és elengedhetetlenek az automatikus tartalomjegyzék generálásához.
    - **Körlevél (Mail merge)**: Személyre szabott, azonos formátumú levelek sokszorosítása egy adatforrás (adatbázis) és egy törzsdokumentum egyesítésével.
    - **Együttműködés (Felhőalapú szerkesztés)**: Csoportmunkák során a diákokat érdemes felhőalapú szolgáltatások (pl. Google Docs) használatára szoktatni, ahol egyidejűleg, közösen szerkeszthetnek egy dokumentumot.

- **A bemutatókészítés tanítása (Digitális történetmesélés)**
    - A prezentációkészítés (digitális mesélés) célja az információk vizuális, lényegretörő és hatékony átadása.
    - **A jó prezentáció szabályai**: 
        - Kevés információ és rövid szövegek diánként, nagyméretű, jól olvasható betűkkel, vizuális elemekkel (képekkel, ábrákkal) kiegészítve.
        - **6×6-os szabály**: Diánként legfeljebb 6 sor, és soronként legfeljebb 6 szó alkalmazása (ajánlásként).
    - **Prezentációs szoftverek és platformok**:
        - *Klasszikus szoftverek*: Microsoft PowerPoint (legelterjedtebb, PPTX), LibreOffice Impress (nyílt forráskódú), Google Diák (webes, csoportmunkához ideális).
        - *Canva*: Webes grafikai platform, drag-and-drop szerkesztéssel, modern sablonokkal és AI funkciókkal, ami könnyű használatot biztosít.
        - *Prezi*: Nem lineáris, hanem egy nagy, zoomolható vásznat (canvas) használó prezentációs rendszer. Látványos, az összefüggések bemutatására kiváló, de kerülni kell a túlzott animációkat, mert zavaró lehet.
        - *Beamer*: A LaTeX prezentációs osztálya, ami elsősorban tudományos és matematikai előadásokhoz ideális.

- **Animációk és áttűnések a prezentációkban**
    - **Áttűnések**: A diák közötti váltást kísérő effektusok (mintha egy mesekönyvben lapoznánk).
    - **Animációk**: A dián lévő egyes elemek (szövegek, képek) mozgását (megjelenés, kiemelés, eltűnés) vezérlő effektusok.
    - *Oktatási (pedagógiai) alapszabály*: Fel kell hívni a tanulók figyelmét, hogy ne essenek túlzásokba! A figyelemelterelés elkerülése végett egy dián/bemutatón belül legfeljebb 2-3 áttűnést és animációt célszerű használni.

- **Formátumok és Adatkezelés**
    - A diákoknak tisztában kell lenniük a legfontosabb formátumokkal: `.docx`, `.odt`, `.txt`, `.rtf`, valamint a PDF (`.pdf`) formátummal, melynek előnye a platformfüggetlenség, a nehezebb módosíthatóság, és hogy a betűkészletek beágyazhatók a nyomdai felhasználáshoz.

## B11. tétel: Weboldalkészítés tanítása.

Forrás: Cholló BSc jegyzet, tankönyvek

- **A weboldalak fajtái és a szerkesztőeszközök kiválasztása**
    - A weblapok készítésének oktatása során először az alapokat és a technológiai lehetőségeket kell tisztázni.
    - **Statikus vs. Dinamikus weboldalak**: Az összetettebb, gyakran frissülő weboldalakhoz CMS (Tartalomkezelő) rendszereket használnak, amelyek a szerveren futva dinamikusan, valós időben állítják elő a böngészőnek küldött kódot. Az oktatásban viszont a statikus oldalak készítésével érdemes kezdeni, ahol a tanulók közvetlenül a HTML-forráskódot szerkesztik.
    - **Szerkesztők**: A WYSIWYG ("Azt kapod, amit látsz") szerkesztők alakhű megjelenítést biztosítanak a vizuális tervezés során. A kódolás oktatásához azonban a szöveges kódszerkesztő alkalmazások (pl. Notepad++, Brackets) a legmegfelelőbbek, mivel ezek támogatják a kódkiemelést, a sorszámozást és a paraméterek felkínálását.

- **A világháló (WWW) és az URL felépítésének tanítása**
    - A W3C (World Wide Web Consortium) – melyet Tim Berners-Lee alapított – koordinálja a webes szabványok kidolgozását.
    - A világhálón lévő dokumentumokat és erőforrásokat az URL (Egységes Erőforrás-helymeghatározó) segítségével érjük el.
    - **Az URL részei**: A cím első része a séma (protokoll), amely a kommunikáció szabályrendszerére utal (leggyakrabban a `http` vagy a titkosított `https` protokoll), ezt követi a tartománynév és a könyvtárszerkezet útvonala. A webcímekben szerepelhetnek lekérdezési paraméterek is, amelyeket a `?` jel után adunk meg, általában `kulcs=érték` formátumban.

- **A HTML nyelv alapjai és a dokumentumstruktúra**
    - A HTML (HyperText Markup Language) egy jelölőnyelv, amelynek az oktatásban is használt legkorszerűbb verziója a HTML5.
    - Az oldalak alapstruktúrája a `<!DOCTYPE html>` deklarációval kezdődik, amely a böngészőnek jelzi az alkalmazott HTML5 szabványt.
    - A `<html>` tagen belül a kód két fő részre oszlik: a fejrészre (`<head>`) és a törzsre (`<body>`).
    - A **`<head>` (Fejrész)** tartalmazza az oldal metainformációit, a keresőrobotoknak szóló adatokat, a stíluslapok csatolását, a böngészőfülön megjelenő címet (`<title>`), valamint itt állítjuk be a magyar ékezetes betűk helyes megjelenítéséhez szükséges `UTF-8` karakterkódolást is (`<meta charset="utf-8">`).
    - A **`<body>` (Törzsrész)** foglalja magában a felhasználó számára ténylegesen megjelenítendő tartalmat.
    - **A HTML objektumok (Tagek)**: Rendszerint nyitó és záró párokból állnak (pl. `<p> Bekezdés </p>`), de léteznek üres típusú, csak nyitó taggel rendelkező elemek is, amelyeknek a működése nem az aktuális tartalomtól függ (ilyen a `<meta>` vagy a `<br>`). Az elemek egymásba ágyazhatók, így a HTML dokumentum egy faszerkezetet (dokumentum részfa) alkot.

- **A tartalom strukturálása (HTML címkék a gyakorlatban)**
    - **Szövegformázás**: A logikai tagolást a címsorok biztosítják `<h1>`-től (legfelső szint) `<h6>`-ig, a szöveges blokkokat a bekezdések (`<p>`), az ezeken belüli új sorokat pedig a sortörések (`<br>`) jelölik. A tartalom vizuális és szemantikai kiemelésére a félkövér (`<b>`) és a dőlt (`<i>`) formázások szolgálnak.
    - **Hivatkozások (Linkek)**: Az `<a>` tag `href` paraméterével adjuk meg a cél URL-t. A weblapon belüli navigációhoz (ugrás az oldal egy konkrét pontjára) az elemek `id` attribútumára hivatkozhatunk a `#` (töredék) jel használatával. A linkek ezen felül indíthatnak fájlletöltést (`download`), vagy e-mail küldését a levelezőprogram megnyitásával (`mailto:`). A megnyitás helyét a `target` attribútum szabályozza (pl. új ablak, keret, vagy legfelső szint: `_top`).
    - **Beágyazott elemek**: Videók vagy más weboldalak az `<iframe>` (keret) taggel integrálhatók, melynél a `sandbox` paraméterrel különböző biztonsági korlátozások (pl. szkriptek futtatásának tiltása) is érvényesíthetők.
    - **Táblázatok**: Létrehozásuk a `<table>` taggel történik, amelyen belül a sorokat (`<tr>`), a fejlépcellákat (`<th>`), az adatcellákat (`<td>`), és a táblázat feliratát (`<caption>`) definiálhatjuk.
    - **Űrlapok**: Az interaktív felületek kialakításakor (pl. jelszó vagy szöveg bekérése) a `<label>` elem strukturálisan hozzákapcsolható a beviteli mezőhöz (`<input>`), így a feliratra kattintva is az űrlapmező lesz aktív.

- **A megjelenés formázása (CSS – Cascading Style Sheets)**
    - A stíluslapok legfőbb célja a weblap kinézetének és tartalmának szétválasztása, amely egyszerűsíti a karbantartást, és lehetővé teszi, hogy egyetlen CSS fájl akár a teljes webhely megjelenését vezérelje. A külső stíluslapokat a HTML fájl fejrészeiben a `<link>` tag segítségével csatoljuk.
    - **Kijelölők (Szelektorok)**: A CSS szabályok alkalmazhatók specifikus osztályokra, azonosítókra, vagy kapcsolatok (pl. leszármazott, közvetlen testvér) alapján is. Léteznek álosztályok is, mint például a nyelv szerinti kijelölés (`:lang`), vagy a tagadás (`:not`).
    - **Rangsor (Kaszkádolás)**: A tanulóknak meg kell érteniük, hogy amennyiben egy HTML objektumra több, egymásnak ellentmondó stílusszabály is érvényes, a CSS egy szigorú rangsor alapján dönti el, melyik utasítás győz.

- **Reszponzív webdesign és Akadálymentesség**
    - **Reszponzív webdesign**: Napjainkban alapvető elvárás, hogy a weboldal felépítése és tartalma automatikusan és optimálisan igazodjon a használt eszköz (okostelefon, tablet, monitor) kijelzőméretéhez, megelőzve ezzel a felesleges nagyítást és görgetést.
    - **Akadálymentesség**: Az oldalakat úgy kell megtervezni, hogy azokat a látássérült, színtévesztő vagy mozgáskorlátozott felhasználók is maradéktalanul használni tudják. Ehhez elengedhetetlen a képernyőolvasó programok támogatása: a képeket és médiatartalmakat szöveges leírással kell ellátni, a hivatkozások szövegének (pl. "Kattints ide" helyett) egyértelműnek kell lennie, és kerülni kell az önműködően induló, zavaró háttérzenéket. A felületnek továbbá egeret nem igénylő, kizárólag billentyűzettel történő navigációt is biztosítania kell.

- **A honlap publikálása**
    - Ahhoz, hogy az elkészült statikus weboldalt bárki elérhesse, a fájlokat – ahol a nyitóoldal neve kötelezően `index.html` – fel kell tölteni egy webes kiszolgálóra (webszerverre). Erre a célra az oktatásban kiválóan használhatók a különféle ingyenes webtárhelyek és verziókövető rendszerek (pl. fast.io, GitHub).

## B12. tétel: Táblázatkezelés tanítása. Adatbáziskezelés tanítása

Források: A7,A8, info érettségi, tankönyvek

- **A táblázatkezelés tanításának alapelvei és fogalmai**
    - A táblázatkezelő programok (pl. Microsoft Excel, LibreOffice Calc, Google Táblázatok) célja az adatok strukturált tárolása, feldolgozása, valamint a számítások automatizálása.
    - **A számolótábla elve**: Az oktatás során meg kell értetni a diákokkal, hogy a cellákba nem a végeredményt (a kiszámolt adatot) írjuk be kézzel, hanem a számítás módját megadó képletet. Az adatok módosulása esetén a szoftver automatikusan újraszámolja az eredményt. *Érdekességként megemlíthető az első táblázatkezelő, az 1979-es VisiCalc történelmi jelentősége.*
    - **Alapfogalmak**: A fájlok munkafüzetekből, azok pedig cellákból álló munkalapokból épülnek fel. Az oszlopokat betűkkel, a sorokat számokkal azonosítjuk (pl. C5). Amelyik cellába épp adatot viszünk be, azt aktív cellának nevezzük.
    - **Adattípusok és formátumok**: A számok, szövegek és logikai értékek mellett kiemelten fontos a **dátum- és időkezelés** tanítása. A táblázatkezelők a dátumokat számokként tárolják (az időszámítás kezdete 1900. január 1.), így két dátum kivonásával könnyedén kiszámítható az eltelt napok száma.

- **Képletek, hivatkozások és függvények**
    - A képletek mindig egyenlőségjellel (`=`) kezdődnek.
    - **Hivatkozások**: A képletek másolásának (a cella jobb alsó sarkának „lehúzásának”) oktatása kulcsfontosságú.
        - *Relatív hivatkozás*: Másoláskor a sorok/oszlopok azonosítója az iránynak megfelelően módosul (pl. `=B2*C2`).
        - *Abszolút hivatkozás*: Ha egy értéket (pl. egy fix egységárat) rögzíteni akarunk, a dollárjellel (`$`) jelezzük, hogy másoláskor ne változzon (pl. `=$C$2`).
    - **Függvények**: Előre elkészített, összetett képletek.
        - *Statisztikai és matematikai*: `SZUM()`, `ÁTLAG()`, `MIN()`, `MAX()`, `DARAB()`.
        - *Feltételes számítások*: Ha csak bizonyos adatokra (pl. csak a fiúk vagy lányok átlagára) vagyunk kíváncsiak, a `DARABTELI` vagy `SZUMHA` függvényeket alkalmazzuk.
        - *Kereső és logikai függvények*: A `HA`, `ÉS`, `VAGY` logikai operátorok, valamint a más táblázatokból adatokat kikereső `FKERES`, vagy `INDEX` és `HOL.VAN` párosok.

- **Vizualizáció, formázás és adatkezelés**
    - **Diagramok**: A számoknál sokkal áttekinthetőbbé teszik az adatokat. Tipikus feladat például egy költségvetés megoszlásának ábrázolása kördiagrammal.
    - **Feltételes formázás**: Az adatok automatikus vizuális kiemelése (pl. jeles osztályzatok zölddel, hibák pirossal) egy megadott feltétel vagy képlet alapján.
    - **Adatkapcsolatok és megosztás**: Az adatok importálása külső szöveges vagy `.csv` fájlokból (vesszővel tagolt értékek). A csoportmunka fontossága miatt a felhőalapú (pl. Google Táblázatok) egyidejű, közös dokumentumszerkesztés oktatása is elengedhetetlen.

- **Az adatbázis-kezelés alapfogalmainak tanítása**
    - Míg a táblázatkezelő kisebb, irodai számításokra való, az adatbázis-kezelő (DBMS) nagy mennyiségű (akár több millió) adat strukturált, konzisztens és biztonságos tárolását végzi el.
    - **Alapfogalmak a relációs modellben**: 
        - *Adattábla*: Az azonos szerkezetű adatok gyűjteménye.
        - *Rekord (Sor)*: Egy adott objektumhoz (pl. egy adott tanulóhoz vagy buszjárathoz) tartozó adatok összessége.
        - *Mező (Oszlop)*: A rekord egy-egy konkrét tulajdonsága (pl. a tanuló neve, magassága, neme).
    - **Kulcsok és kapcsolatok**: 
        - Az *elsődleges kulcs* egyértelműen és ismétlődésmentesen azonosít egy rekordot.
        - Az *idegen kulcs* egy másik tábla elsődleges kulcsára hivatkozik, így teremtve kapcsolatot (1:1, 1:N, N:M) a táblák között. A redundanciát normalizációval (pl. 3NF) csökkentjük.

- **Adatok lekérdezése, szűrése és rendezése**
    - A mindennapi életből vett példák (pl. menetrendek, webáruházak, mozijegy-foglalás) kiválóan alkalmasak a keresések és szűrések modellezésére.
    - **A szűrő (Tésztaszűrő analógia az oktatásban)**: Ahogy a tészta leszűrésekor elválasztjuk a hasznos anyagot a feleslegestől (főzővíz), az adatbázisok szűrői is csak a feltételeknek megfelelő sorokat hagyják meg a képernyőn, a többit elrejtik. Logikai (`AND`, `OR`, `NOT`) és összehasonlító (`<`, `>`, `=`) operátorokat használunk.
    - **Rendezés**: A szűrt adatokat ábécérendbe, nagyság vagy időrend szerint tehetjük sorba.

- **Lekérdezések és jelentések**
    - **Lekérdezések**: Egy vagy több táblából válogatják össze a felhasználó számára éppen szükséges mezőket, kiszűrve a feleslegeseket.
        - *Számított mezők*: Olyan adatok, amelyek a meglévőkből kiszámolhatók (pl. ár és mennyiség alapján a fizetendő összeg), így tárolásukkal helyet spórolunk.
        - *Aggregáló lekérdezések*: Összegeznek, átlagolnak, vagy a legkisebb/legnagyobb értékeket keressük velük.
    - **Jelentések**: A lekérdezések nyomtatásra kész, dekoratív, csoportosított és összesített megjelenítései (pl. egy kinyomtatott számla vagy repülőjegy).

- **Az SQL nyelv és a közérdekű adatbázisok**
    - Bár a weben általában grafikus felületen kattintva keresünk, a relációs adatbázisok szabványos nyelve az **SQL**.
    - Fő elemei: **DDL** (Adatdefiníciós utasítások a sémák és táblák létrehozására: `CREATE`, `ALTER`, `DROP`) és **DML** (Adatmódosító utasítások a rekordok felvételére, törlésére, lekérdezésére).
    - **Közérdekű adatbázisok**: A diákoknak meg kell tanulniuk az olyan nyilvános, hiteles adatbázisok használatát, mint a KSH statisztikái, a KIR, vagy a különböző könyvtári rendszerek.

## B13. tétel: Etikus és biztonságos internethasználat, online kommunikáció tanítása.

Forrás: Cholló tananyag, tankönyv

- **Az etikus és biztonságos internethasználat tanításának módszertani kihívásai**
    - Az internet önmagában nem jó vagy rossz, hanem egy eszköz (akárcsak egy kés vagy a szabadság), amelynek a hasznos és veszélytelen alkalmazását tanulni kell.
    - Az információs technológiák oktatásának legnagyobb kihívása, hogy nem elegendő pusztán átadni az ismereteket (szabályokat, beállításokat). A tanárnak a mindennapi online tevékenységekre többnyire nincs rálátása, ezért el kell érnie, hogy a diákokban olyan **biztonsági és etikai normák (attitűdök)** alakuljanak ki, amelyek miatt a tanár távollétében is helyesen fognak cselekedni.
    - **Módszertani megközelítések**: A puszta számonkérés helyett a meggyőzésre kell helyezni a hangsúlyt. Ehhez a mindennapi életből vett konkrét példákat, megtörtént eseteket kell használni, amelyek érzelmeket is kiváltanak a diákokból. A témákat (pl. adathalászat, álprofilok) érdemes problémaközpontúan felvetni, és törekedni kell a Bloom-féle taxonómia magasabb szintjeinek (elemzés, értékelés, teremtés) elérésére.
    - Fontos a szülők bevonása és képzése is, mert gyakran nincsenek tisztában a gyermekeiket fenyegető online veszélyekkel, vagy nem rendelkeznek elegendő informatikai tudással a mediációhoz.

- **Az online kommunikáció formái és eszközei**
    - A mindennapi kommunikációnk ma már jórészt az online térben zajlik, amelynek két fő formája van az időbeli lefolyás szerint:
        - **Szinkron kommunikáció**: A felek egy időben vannak jelen a hálózaton (pl. chat, Skype, Teams, Zoom videókonferenciák).
        - **Aszinkron kommunikáció**: Az üzenetküldés és az olvasás idõben elválik (pl. e-mail, fórumok, blogok).
    - **Közösségi oldalak**: Az interaktivitásra (Web 2.0) épülő szolgáltatások (Facebook, Instagram, TikTok, Reddit), ahol a felhasználó a tartalmak fogyasztója és előállítója is egyben. Az oktatás során ki kell térni a biztonsági beállításokra (pl. kétfaktoros azonosítás, profil láthatósága, letiltások).

- **A hitelesség és a hamis információk (Álhírek / Fake news) kezelése**
    - Az internet nem ellenőrzött médium, bárki publikálhat rajta, így gyakoriak a hamis, megtévesztő információk (féknyúz, hoax). Ezeket gyakran szenzációhajhász módon (kattintásvadász céllal) fogalmazzák meg, hogy minél több reklámbevételt generáljanak.
    - A kutatások szerint **a felhasználók az álhíreket 70%-kal nagyobb valószínűséggel osztják meg**, mert azok több újdonságot tartalmaznak és élénk érzelmi reakciókat váltanak ki.
    - **Szűrőbuborék (Véleménybuborék)**: Az algoritmusok a korábbi választásaink alapján szűrik az információkat, így többnyire csak a sajátunkkal megegyező véleményekkel találkozunk. Ez a "szabadság illúziója", ami megszünteti a tisztánlátáshoz elengedhetetlen egészséges vitát.
    - **A megbízhatóság ellenőrzésének oktatása**: A diákoknak meg kell tanítani a közzétevő hitelességének vizsgálatát (pl. van-e szaktudása, érdeke a megtévesztésben), a dátumok ellenőrzését (gyakran régi híreket állítanak be aktuálisként), és a tények, illetve a szubjektív vélemények megkülönböztetését.

- **Adatvédelem, adatbiztonság és a digitális lábnyom**
    - **Digitális lábnyom**: Az online tevékenységünk során (keresések, kattintások, feltöltött képek, helyadatok) keletkezett, különböző szervereken tárolt adatok összessége.
    - Fel kell hívni a tanulók figyelmét, hogy a látszólag személytelen adatok összekapcsolásával (pl. irányítószám, nem, születési dátum) az emberek többsége beazonosítható. Az "ingyenesnek" hirdetett szolgáltatások valójában a mi adatainkkal fizettetnek, amiket eladnak reklámcélokra vagy befolyásolásra.
    - **Megosztás előtti mérlegelés**: Csak olyat szabad közzétenni, amit később sem bánunk meg, hiszen az internet nem felejt (mindig készülhetnek másolatok). Tisztázni kell, hogy egy zárt csoportban (kisebb nyilvánosság előtt) elkövetett jogsértés nem semmisíti meg a cselekmény súlyát.
    - **Adatbiztonság és védekezés**: Erős jelszavak használata (különböző oldalakon különböző jelszavakkal), kétfaktoros azonosítás, vírusirtók és tűzfalak alkalmazása, valamint a gyanús, ismeretlen levelek (spam) felismerése. Személyes adatainkat védi az Európai Unió GDPR rendelete is.

- **Viselkedés az online térben: Netikett és Internetes zaklatás (Cyberbullying)**
    - **Netikett**: Az online kommunikáció illemszabályai. Alapelve, hogy a hálózaton is úgy viselkedjünk, ahogy azt a valós életben tennénk. Tilos például csupa nagybetűvel írni, mert az az interneten kiabálásnak számít.
    - **Internetes zaklatás (Cyberbullying)**: Visszatérő megalázás, szidalmazás, kirekesztés az online térben, amely elől a diák nem tud elmenekülni, és általában nagy nyilvánosság előtt zajlik. Főbb formái: kibeszélés, lángháború, kiközösítés, identitáslopás.
    - **A zaklatás kezelése**: A megelőzésben kulcsszerepe van a pozitív osztálylégkör és a bizalom kialakításának. Nagyon hatékony lehet a kortársmentorok (kortárssegítők) képzése, mert a tinédzserek az esetek 67%-ában a kortársaikhoz fordulnak először segítségért. Fontos szabály, hogy a támogatók ne álljanak le a zaklatókkal nyilvános kommentháborúba, hanem privátban nyújtsanak segítséget az áldozatnak.

- **Álprofilok és online társkeresés veszélyei**
    - A virtuális térben bárki kiadhatja magát másnak, amit a gyerekek sokszor nem vesznek komolyan.
    - Az álprofilokat gyakran használják társkeresésre, de pénzügyi csalásokra, adatgyűjtésre vagy pedofil szándékokkal is létrehozhatják őket (pl. az #iamalone hashtageket figyelve). 
    - Az oktatás során meg kell tanítani a gyerekeket arra, hogy ne jelöljenek vissza ismeretleneket, és a gyanús profilokat korlátozott listákba tegyék. Ha valakinek a személyazonossága kérdéses, olyan információra kell rákérdezni, amit csak a valódi ismerős tudhat.

## B14. tétel: A közösségi oldalak használatával, az információ megosztásának előnyeivel, felelősségével és veszélyeivel, a személyes adatok védelmével kapcsolatos tudnivalók tanítása. 

- **A közösségi oldalak szerepe és hatása a mindennapokban**
    - A Web 2.0 forradalmával az internet interaktívvá vált: a felhasználók már nemcsak tartalomfogyasztók, hanem maguk is tartalmat (képeket, posztokat, videókat) állítanak elő. 
    - **A legnépszerűbb platformok**: A diákok korosztálytól függően számos felületet használnak (Facebook, Instagram, Snapchat, TikTok, Reddit, Discord stb.), amelyek funkciói eltérőek (pl. a Snapchatnél az azonnal eltűnő üzenetek illúziója, a TikToknál a rövid videók dominálnak).
    - **A használat előnyei**: A közösségi oldalak megkönnyítik a kapcsolattartást, teret adnak az önkifejezésnek, és a hasonló érdeklődésű emberek a világ bármely pontjáról közösségeket alkothatnak. A sikerek megosztása és a közösségi értékelés (lájkok) motiváló hatású lehet.
    - **A túlzott használat és az idealizált énképek veszélyei**: Az emberek hajlamosak a valóságnál sokkal pozitívabb képet, egy "idealizált avatárt" mutatni magukról (pl. csak a jól sikerült pillanatokat osztják meg). A diákok ezt látva azt hihetik, hogy mások élete tökéletes, ami a saját önértékelésük romlásához, szorongáshoz vezethet. Az oktatás során tudatosítani kell, hogy a fiatalok önértékelése ne kizárólag a lájkok számától függjön.
    - **Véleménybuborék (Szűrőbuborék)**: Az oldalak algoritmusai azt a célt szolgálják, hogy a felhasználó minél több időt töltsön a felületen, ezért a korábbi kattintások alapján főként olyan tartalmakat dobnak fel, amikkel a felhasználó amúgy is egyetért. Emiatt megszűnik a tisztánlátáshoz és a kulturált vitához szükséges egészséges, ellentétes véleményekkel való találkozás.

- **A megosztás felelőssége és veszélyei**
    - **Az internet nem felejt**: Amit egyszer feltöltünk, arról szinte azonnal másolatok készülhetnek. Még ha később le is töröljük (mert megbántuk vagy megváltozott az értékrendünk), az adatok örökre a hálózaton maradhatnak.
    - **Szerzői és személyiségi jogok**: A diákoknak meg kell tanítani, hogy másokról készült képeket, videókat vagy személyes információkat csak az **érintettek beleegyezésével** szabad közzétenni. Súlyos károkat okozhat a bizalmas információk (pl. intim fotók - szexting) engedély nélküli terjesztése, ami gyakran zsarolásba vagy internetes zaklatásba (cyberbullying) torkollik.
    - **A továbbosztás felelőssége és a pánikkeltés**: Egy valótlan hír (álhír, hoax) megosztása akár a valós életben is tragédiához vezethet (pl. a West-Balkán diszkótragédiánál a közösségi médiában terjedő késeléses rémhír is fokozhatta a pánikot). A felhasználó a tartalom továbbosztásával is felelősséget vállal.
    - **Zárt csoportok illúziója**: Tisztázni kell, hogy egy jogsértő vagy bántó megosztás súlyát nem semmisíti meg az, ha az egy zárt (pl. osztály-) csoportban történik, hiszen onnan is könnyedén kiszivároghat.

```mermaid
flowchart TD
    A[Megosztás előtti mérlegelés] --> B{Mi a célom vele?}
    B --> C{Kik láthatják?}
    C --> D{Később sem bánom meg?}
    D -->|Nem vagyok benne biztos| E[INKÁBB NE OSZD MEG!]
    D -->|Biztosan nem bánom| F{Sértek vele másokat?}
    F -->|Igen / Nincs engedélyem| E
    F -->|Nem, van engedélyem| G[MEGOSZTHATÓ TARTALOM]
```

- **A személyes adatok védelme és a digitális lábnyom**
    - **Személyes adat**: Minden olyan információ, amely alapján egy természetes személy beazonosítható (pl. név, lakcím, születési idő, IP-cím).
    - **Digitális lábnyom**: Az online jelenlétünk során keletkezett adatok összessége (keresések, kattintások, GPS-koordináták, lépésszámláló adatai). A nagy szolgáltatók (Google, Facebook) és a weblapokon lévő "sütik" (cookies) folyamatosan gyűjtik ezeket az adatokat.
    - **Az ingyenesség ára (Adatbrókerek)**: Fel kell hívni a tanulók figyelmét arra, hogy az "ingyenesnek" hitt szolgáltatásokért valójában az **adatainkkal fizetünk**. A látszólag személytelen adatokból (pl. pusztán az irányítószám, nem és születési dátum alapján az emberek 87%-a beazonosítható) az adatbrókerek profilokat építenek, amelyeket célzott reklámokra, politikai befolyásolásra, vagy biztosítóknak is eladhatnak.
    - **Védekezés és biztonsági beállítások**:
        - *Jelszavak és belépés*: Különböző oldalakra eltérő, erős jelszavakat kell használni. Nagyon fontos a **kétfaktoros azonosítás** (2FA) bekapcsolása, ami a jelszó mellett pl. egy telefonos megerősítést is kér.
        - *Adatvédelem (GDPR)*: Az Európai Unió adatvédelmi rendelete védi a magánszférát, szabályozva, hogy a cégek mennyi ideig és milyen céllal kezelhetik az adatainkat.
        - *Közösségi oldalak beállításai*: Rendszeresen ellenőrizni kell, hogy ki láthatja a posztokat (nyilvános vagy privát fiók), és óvatosnak kell lenni az ismeretlenek visszajelölésével, hiszen gyakoriak az adathalász, pénzszerző vagy pedofil célú **álprofilok**.
        - *Adathalászat és csalások*: Óvakodni kell a túl szépnek tűnő nyereményjátékoktól, amelyek célja a személyes adatok (vagy banki adatok) ellopása.

- **Módszertani szempontok a témakör tanításához**
    - **A legfőbb kihívás az attitűdformálás**: A tanár többnyire nem látja, hogy a diák mit csinál az online térben. Ezért nem elég, ha a diák puszta ismeretként "visszamondja" a szabályokat (pl. egy dolgozatban); el kell érni, hogy belső meggyőződésből, a tanár távollétében is biztonságosan és etikusan cselekedjen.
    - **Érzelmi bevonódás és valós példák**: A száraz jogszabályok helyett mindennapi, a diákokhoz közel álló példákkal, megtörtént esetekkel (pl. álprofilos átverések) kell érzelmeket is kiváltani. Ez segíti az ismeretek mélyebb rögzülését, és a Bloom-féle taxonómia magasabb szintjeinek (pl. elemzés, értékelés) elérését.
    - **Nyitott és bizalmi légkör**: Ahhoz, hogy a diákokat meg lehessen győzni, olyan osztálylégkörre van szükség, ahol bátran elmondhatják a véleményüket, tapasztalataikat, és meg lehet cáfolni a tévhiteiket. Ugyancsak fontos a szülők bevonása és képzése, mert gyakran a felnőttek sincsenek tisztában a digitális világ veszélyeivel.

## B15. tétel: Az iskola és az informatikatanár szerepe a digitális függőségek, illetve az internetes zaklatás megelőzésében és kezelésében. 

- **Az informatikatanár és az iskola speciális szerepe**
    - Az információs technológiák oktatásának legnagyobb kihívása, hogy a puszta ismeretátadás nem elegendő. Mivel a tanárnak szinte semmi rálátása nincs a diákok online tevékenységére, **olyan belső biztonsági és etikai normákat (attitűdöt) kell kialakítania**, amelyek mentén a diákok a tanár távollétében is helyesen cselekszenek.
    - **A bizalom és a hitelesség**: A diákok gyakran úgy érzik, hogy a szüleik vagy a többi tanáruk nem érti a digitális világukat (pl. Snapchat, közösségi média). Az informatikatanárt viszont technikai kérdésekben tájékozottabbnak tartják, és kevésbé tartanak attól, hogy a problémák hallatán indokolatlanul eltiltja őket az internettől. Emiatt a zaklatási vagy függőségi esetekben sokkal hamarabb mernek tőle segítséget kérni.
    - **Beépítés a tananyagba**: A tanár a biztonságos internethasználatot úgy is oktathatja, hogy más témakörök (pl. szövegszerkesztés) forrásfájljaiként adatvédelemről vagy netikettről szóló szövegeket használ.
    - **Iskolai szabályozás**: Az informatikatanárnak kiemelt szerepe van az iskola házirendjének és Szervezeti és Működési Szabályzatának (SZMSZ) informatikai szempontú kidolgozásában, a digitális eszközök elfogadható használatának definiálásában.

- **A digitális függőségek megelőzése és kezelése az iskolában**
    - A túlzott digitális eszközhasználat (képernyőfüggőség, játékfüggőség) gyakran a mindennapi problémák elől való menekülést vagy a hiányzó önbecsülést és érzelmi biztonságot hivatott pótolni.
    - **Az iskola szerepe a megelőzésben**:
        - **Jelek felismerése**: A pedagógusoknak fel kell figyelniük a függőség felé sodródó diák tüneteire, mint a magányosság, kialvatlanság, vagy a korábbinál türelmetlenebb, agresszívebb viselkedés.
        - **Szabályok és alternatívák**: Az iskolában kompromisszumos szabályokat kell hozni (pl. telefonhasználat csak bizonyos szünetekben vagy tanári engedéllyel). A teljes tiltás nem működik; helyette **valós, vonzó offline alternatívákat** (sport, kirándulás, társasjáték) kell biztosítani a diákoknak.
        - **Játékosítás (Gamification)**: A tanár a függőséget okozó programok mechanizmusait (gyors visszajelzés, sikerélmény, autonómia) beépítheti az oktatásba, így a tanulást teszi vonzóbbá.
    - **Kezelés és beavatkozás**: Ha a diák már problémákkal küzd (pl. éjszakába nyúló játék miatt fáradt), **a tanár ne mentse fel a következmények alól** (ne nézze el a fáradtságát), mert a diáknak meg kell éreznie a tettei súlyát a változáshoz. A leszokás apró lépésekből áll, és a diáknak is akarnia kell.

- **Az internetes zaklatás (Cyberbullying) megelőzése**
    - A zaklatás online formája elől a diák nem tud elmenekülni, az elkövetőt pedig a névtelenség (anonimitás) bátorítja fel. A diákok szerint az elkövetés fő oka sokszor nem az áldozat mássága, hanem a **csoportnyomás és a megfelelési vágy**.
    - **Pozitív osztálylégkör**: A pedagógusnak azonnal le kell állítania a folyamatos – akár ironikus – sértegetéseket, "savazásokat", mert ezek a zaklatás előkészítői. Toleráns, az egymás segítését támogató normát kell kialakítani.
    - **A potenciális áldozatok segítése**: A kiközösített, magányos gyermekek válnak a legkönnyebben áldozattá. A tanárnak dicsérettel, személyre szabott feladatokkal kell **sikerélményhez juttatnia** őket, hogy nőjön az önbizalmuk és a megbecsülésük a társak körében.
    - **Érzékenyítés**: Projektnapokon, digitális témaheteken külső szakemberek (rendőrök, ügyvédek) bevonásával, vagy drámapedagógiai szerepjátékokkal kell tudatosítani a tettek jogi és lelki következményeit. 

- **A zaklatási esetek kezelése (Intervenció)**
    - A cél nem csupán a büntetés, hanem az áldozat fájdalmának enyhítése és a helyzet normalizálása (resztoratív sérelemkezelés).
    - **Külön beszélgetések**: A tanárnak először külön-külön kell beszélnie az áldozattal és az elkövetővel.
    - **A nyilvánosság mellőzése**: Nem mindig jó ötlet az esetet az egész osztály vagy egy szülői értekezlet előtt azonnal kiteregetni. Ha az áldozat nem egyezik bele a nyilvános (osztálytermi) megbeszélésbe, a nyilvánosságra hozatal csak ronthat a helyzetén, és további bántalmazáshoz vezethet.
    - **Utókövetés**: Néhány hét elteltével a tanárnak feltétlenül érdeklődnie kell az érintetteknél, hogy valóban megoldódott-e a probléma.

- **A szülők és a kortársak bevonása**
    - **Szülők képzése**: A felnőttek jelentős része nincs tisztában a gyerekek által használt felületekkel és a rájuk leselkedő veszélyekkel. Az iskolának (és kiemelten az informatikatanárnak, akinek a tudását a szülők hitelesebbnek fogadják el) **képzéseket kell szerveznie a szülők számára**, hogy megtanulják a mediáció és a biztonsági beállítások fontosságát.
    - **Kortársmentor (Kortárssegítő) programok**: A felmérések szerint az áldozatok az esetek 67%-ában a barátaikkal beszélik meg először a zaklatást. Az iskola kiképezhet kortársmentorokat, akiknek feladata a kirekesztett diákok bevonása a közösségbe, a problémák észlelése és az áldozatok lelki támogatása. Az informatikatanár ezen mentorok technikai és digitális felkészítését is magára vállalhatja.

> C tételek forrásai: rendelkezésre álló szakirodalom, NotebookLM

## C1. tétel: A tanuló személyiségének fejlesztése, az egyéni bánásmód érvényesítése

> énfejlődés; szocializáció: családi és intézményes nevelés; tanulási nehézség, diszlexia; hátrányos helyzet; magatartási probléma

- **Szocializáció: Családi és intézményes nevelés**
    - A szocializáció az a folyamat, amelynek során a biológiai egyén társas lénnyé válik, és fokozatosan elsajátítja az adott kultúra és társadalom normáit, ismereteit.
    - **Elsődleges szocializáció (Család)**: A korai évek és az anya-gyermek kötődés kitüntetett fontosságú a fejlődésben. A család mintegy szűrőként működik: a gyermek a család értékrendjén átszűrve találkozik a társadalommal. A megfelelő szülői nevelési stílus és az érzelmi biztonság alapozza meg a gyerek későbbi iskolai beilleszkedését és teljesítményét.
    - **Másodlagos szocializáció (Iskola)**: Az iskola a tágabb társadalom szerkezetét és szerepeit tükrözi. Itt a gyerek megtapasztalja, hogy sikere a teljesítményétől és a szabályok elsajátításától függ. **Pedagógiai alapelv**, hogy az intézményes nevelés akkor a leghatékonyabb, ha rá tud épülni a családi szocializációra, megérti és elismeri az otthonról hozott értékeket.

- **Az „én” fogalma és az énfejlődés az iskolában**
    - A személyiségünk magja az „én” (szelf), azaz ahogyan önmagunkra gondolunk. Ennek központi eleme az **önértékelés (önbecsülés)**, amely azt mutatja meg, mennyire tartjuk magunkat értékesnek vagy kompetensnek.
    - **Az iskola hatása az énképre**: Míg a családban a gyermeket (jó esetben) feltétel nélkül elfogadják, az iskolában folyamatos, mindennapos értékelésnek (osztályzatok, dicséret, szidás) van kitéve, ami drasztikusan formálja az énképét.
    - **Szociális összehasonlítás**: Kisiskolás kortól a gyerekek önmagukat a kortársaikhoz (és a tanári elvárásokhoz) mérik. Ha egy rossz tanuló folytonos kudarcot él meg, énképe negatívvá válik, ami **alulteljesítéshez** vezet (pl. védekezésből visszautasítja a feladatokat, vagy azt mondja: „én ehhez úgyis buta vagyok”).
    - **A pedagógus feladata**: Carl Rogers humanisztikus pszichológiája szerint a „teljességgel működő személyiség” kibontakozásához az iskolában is szükség van a **feltétel nélküli elfogadásra**. A tanárnak segítenie kell a diákot abban, hogy a reális önértékelése kialakuljon, és az iskolai kudarcot ne a képességei teljes hiányának, hanem például a megváltoztatható erőfeszítés hiányának tulajdonítsa.

- **Iskolai tanulásra való készenlét, tanulási nehézségek és diszlexia**
    - A tanulásra való készenlét nemcsak kognitív (gondolkodási) fejlettséget jelent, hanem **viselkedésszabályozási és érzelmi (motivációs)** érettséget is (pl. a gyerek tudjon figyelni, a padban ülni, indulatait késleltetni).
    - **Speciális tanulási nehézség (Zavar)**: Akkor beszélünk róla, ha egy *átlagos vagy átlag feletti intelligenciájú* gyerek – a normális oktatási körülmények ellenére – jelentős elmaradást mutat az olvasás, írás vagy számolás területén. Nem értelmi fogyatékosság vagy érzékszervi hiányosság okozza.
    - **Diszlexia (Olvasási zavar)**: Hátterében vizuális vagy fonológiai (beszédhang-feldolgozási) kognitív zavarok állnak. Tünete a lassú, akadozó olvasás, a betűtévesztés. 
    - **Pszichológiai veszélye**: A diszlexiás gyerek a sorozatos kudarcok miatt másodlagos pszichés sérüléseket szenvedhet (pl. szorongás), és lemond a tanulásról. Az egyéni bánásmód keretében a pedagógusnak sikerélményt kell biztosítania számára más (pl. szóbeli) területeken.

- **Hátrányos helyzet: Amikor nem a gyerekkel van a baj...**
    - A pedagógusok hajlamosak a tanulási és viselkedési problémákat kizárólag a gyerek képességhiányának vagy a rossz családi háttérnek tulajdonítani, elfelejtve az iskola és a pedagógiai módszerek felelősségét.
    - **Az esélyegyenlőtlenség okai**: Az iskola egy meghatározott (középosztálybeli) értékrendet, kultúrát és nyelvet vár el. A hátrányos szocioökonómiai státuszú (alacsonyabb jövedelmű, alacsonyabb iskolázottságú szülőkkel rendelkező) gyerekek sokszor azért teljesítenek rosszul, mert otthoni kultúrájuk és az iskola elvárásai nem illenek össze. Esetükben a továbbtanulási szándék is sokkal alacsonyabb.
    - Ezt a helyzetet tovább ronthatja a **Pygmalion-effektus** (önbeteljesítő jóslat), amikor a tanár a gyerek származása alapján eleve kevesebbet vár el tőle.
    - A pedagógus feladata a **reziliencia** (rugalmas ellenálló képesség) és a belső kontrollos attitűd fejlesztése, amely segít a hátrányok leküzdésében. 

- **Magatartási problémák okai és pedagógiai kezelésük**
    - **Fogalma**: Problémásnak azt a viselkedést nevezzük, amely az adott életkorban és szociális közegben elvárt (átlagos) magatartástól negatív irányban eltér, és zavarja a tanórát vagy a közösséget.
    - **Okai (Multikauzális háttér)**:
        1. *Biológiai tényezők*: Az idegrendszer sajátosságai, temperamentum, fáradékonyság.
        2. *Pszichoszociális tényezők*: Családi konfliktusok, válás, érzelmi biztonság hiánya, vagy maga az iskolai kudarc és a rossz tanítási módszer.
    - **Megoldási javaslatok és a pedagógus eszközei**:
        - **A tett és a személy szétválasztása**: Alapszabály, hogy soha ne a gyermek személyiségét (pl. „rossz vagy”), hanem a konkrét, megváltoztatható viselkedését kritizáljuk (pl. „zavar, hogy beszélgetsz”).
        - **„Tedd dicsérhetővé!”**: A magatartászavaros gyerek a negatív figyelemhez van szokva. A tanárnak meg kell ragadnia a legkisebb pozitívumot is, és azt kell megdicsérnie, hogy a gyerek érezze az elfogadást.
        - **Segítő beszélgetés**: A prédikálás, utasítás vagy azonnali büntetés helyett értő figyelemmel (aktív hallgatással) kell odafordulni a diákhoz, hogy meg tudja fogalmazni a frusztrációját, és ne a viselkedésével kelljen azt „kijátszania” magából.

```mermaid
flowchart TD
    A[A tanuló személyiségének fejlesztése] --> B[Szocializációs háttér]
    A --> C[Énkép és Önértékelés]
    A --> D[Tanulási és Magatartási nehézségek]

    B --> B1[Család: Érzelmi alapok, minták]
    B --> B2[Iskola: Társadalmi normák, kortársak]
    
    C --> C1[Tanári értékelés hatása]
    C --> C2[Szociális összehasonlítás]
    
    D --> D1[Hátrányos helyzet: Kulturális különbségek]
    D --> D2[Diszlexia: Specifikus, kognitív zavar]
    D --> D3[Magatartási zavar: Bio-pszicho-szociális okok]
    
    D3 --> E[Pedagógiai megoldások: <br> Elfogadás, Tett/Személy szétválasztása, Dicséret]
```

## C2. tétel: A tanulói csoportok, közösségek alakulásának segítése, fejlesztése

> az osztály mint csoport, csoportfolyamatok, feladatvégzés csoportban; normák és normaszegés; népszerűség és elutasítás; versengés és együttműködés

- **Az osztály mint csoport és a csoportfolyamatok**
    - Az iskolai osztály alapvetően egy **formális csoport**, amelyet meghatározott célból (tanulás, oktatás) hoznak létre mesterségesen, a tagok kezdetben gyakran nem is ismerik egymást. A formális kereteken belül azonban rokonszenv alapján hamar kialakulnak az **informális csoportok** is, amelyek elsősorban érzelmi támaszt nyújtanak.
    - **A csoportfejlődés fázisai**: Ahhoz, hogy egy osztály valódi, jól működő közösséggé váljon, időre és meghatározott fejlődési szakaszokra van szükség:
        1. *Alakulás (forming)*: A tagok ismerkednek, bemutatják önmagukat. A pedagógus ezt gólyatáborral vagy közös játékokkal, kirándulásokkal segítheti
        2. *Viharzás (storming)*: Kialakul a hierarchia, megtörténik a státusok és szerepek (pl. ki lesz a vezető) elosztása, ami gyakran konfliktusokkal jár.
        3. *Normaképzés (norming)*: A csoport kialakítja a saját belső szabályrendszerét, amihez a tagoknak igazodniuk kell.
        4. *Működés (performing)*: Ha a csoport sikeresen túljutott az előző szakaszokon, a feladatok (tanulás) megoldására tud koncentrálni.
        5. *Megszűnés (ending)*: A közös cél elérése (pl. ballagás) után a csoport felbomlik.
    - **A működő csoport jellemzői**: Sherif klasszikus táborkísérletei alapján egy csoportot a közös célok, az együttes tevékenység, a kialakult hierarchia és szerepek, a csoportszokások, valamint a tagokban kialakuló **„mi”-tudat** (a csoporthoz tartozás erős érzése) jellemez.

- **Népszerűség, elutasítás és a csoportszerkezet**
    - A csoportban elfoglalt hely (státus) erősen befolyásolja a tanulók önértékelését és iskolai jólétét. A népszerűség okai az életkorral változnak: a szociális ügyesség, az empátia, a konfliktusmegoldó képesség, valamint a fizikai vonzerő növeli az elfogadottságot, míg a furcsa vagy agresszív viselkedés rontja azt.
    - **Szociometriai típusok**: A választások alapján megkülönböztetünk *népszerű* (sok pozitív választás), *szeretetre méltó* (kevés, de pozitív választás), *elszigetelt* (kevés, és többnyire negatív választás), valamint *visszautasított* (sok negatív választás) tanulókat.
    - A pedagógusnak a szociometria (pl. Mérei-féle több szempontú szociometria) felvételével érdemes feltérképeznie az osztály rejtett kapcsolati hálóját.
    - *Pedagógiai kihívás*: Az elutasított (peremre szorult) gyerekek egy esetleges iskolaváltás után („tiszta lap”) is hajlamosak újra reprodukálni a korábbi visszautasított helyzetüket. Ezért az elszigetelődésen az osztály légkörének tudatos, elfogadást célzó formálásával kell segíteni.

- **Normák, normaszegés és csoporthoz igazodás**
    - A **csoportnormák** a közösség által elfogadott és elvárt viselkedési szabályok. A tanulók korábbi iskolai és családi tapasztalataikból is hoznak magukkal normákat.
    - **Csoportnyomás és konformitás**: Solomon Asch kísérletei rávilágítottak, hogy a csoport nyomása alatt a személyek gyakran a nyilvánvalóan helytelen válaszokat is elfogadják. Ennek oka lehet az önbizalomhiány (azt hiszik, a többiek jobban tudják) vagy a **behódolás** (félnek a csoport rosszallásától vagy a kinevetéstől).
    - **Normaszegés és egyéniségvesztés**: Csoportban a felelősségvállalás megoszlik, így a tanulók (főleg felügyelet nélkül) hajlamosabbak a normaszegésre, rongálásra, vagy a gyengébbek bántalmazására. Ezt az egyéni felelősség fokozásával lehet ellensúlyozni.
    - **Normák mint öndefiníciók**: Előfordul, hogy egy gyengébb tanulmányi eredményű osztály az önbecsülése védelmében az iskola normáival való *ellenazonosulást* választja (pl. a nem tanulást vagy a tanárokkal való nyílt szembenállást tartják „vagányságnak”).
    - **A pedagógus feladata (Tudatos normaalakítás)**: Thomas Gordon javaslata alapján érdemes a szabályokat a tanulókkal közösen, a szempontjaikat bevonva megalkotni (szabályalkotó gyűlés). A közösen hozott normákat a diákok sajátjuknak érzik, így sokkal inkább betartják és egymással is betartatják azokat.

- **Feladatvégzés csoportban: Társas serkentés és lazsálás**
    - **Társas serkentés (Facilitáció)**: A társak puszta jelenléte az egyszerű vagy jól begyakorolt feladatoknál növeli az izgalmi (arousal) szintet, ami javítja a teljesítményt.
    - **Társas gátlás (Inhibíció)**: Bonyolult, új vagy még nem elsajátított feladatoknál a társak (közönség) jelenléte rontja a teljesítményt a fellépő szorongás miatt.
    - **Társas lazsálás**: Csoportos feladatvégzéskor az egyén hajlamos kevesebb energiát befektetni, mint ha egyedül dolgozna. Ennek *motivációs oka* (azt gondolja, majd a többiek megcsinálják, elvész az egyéni felelősség) és *koordinációs oka* (a tagok akadályozzák egymást a munkaszervezés hiánya miatt) egyaránt lehet.

- **Versengés és együttműködés (Kooperáció)**
    - **Versengés**: Növeli az izgalmat és az egyéni teljesítményt az egyszerű feladatokban. A csoportok közötti versengés (pl. sportversenyek) kifejezetten növeli a saját csoporton belüli összetartást (kohéziót). Hátránya viszont, hogy szorongást kelt, ellenségességhez vezethet, a folyamatosan vesztes diákok pedig feladhatják a próbálkozást.
    - **Együttműködés (Kooperáció)**: A modern társadalomban a kooperatív készségek elengedhetetlenek. Bár az iskolában a versengés dominál, a pedagógusnak törekednie kell az együttműködést igénylő **kooperatív munkaszervezési formák** alkalmazására.
    - **Kooperatív technikák**: Lényegük a résztvevők *kölcsönös egymásrautaltsága* (interdependencia), ahol a feladatot csak közösen tudják megoldani.
        - *Mozaik I. és II. (Jigsaw)*: A tananyagot részekre bontják. Minden csoporttag egy adott rész „szakértője” lesz, amit a többieknek neki kell megtanítania. Így mindenki munkájára szükség van a sikerhez.
        - *Csoportjutalom egyéni teljesítményért*: A csoport értékelését a tagok egyéni fejlődésének átlaga adja, így a diákok érdekeltté válnak abban, hogy a gyengébb társaiknak is segítsenek (tutortanítás).
    - **A csoportos feladatok típusai**: A teljesítmény értékelése szempontjából beszélhetünk *additív* feladatról (pl. kötélhúzás, a teljesítmények összeadódnak), *kiegyenlítő* feladatról (az átlag számít), *elválasztó* feladatról (a legjobb tag megoldása a csoport eredménye) és *konjunktív* feladatról (a leggyengébb tag határozza meg a sikert, pl. hegymászás).

## C3. tétel: Szakmódszertani és szaktárgyi tudás

> ismeretek elsajátítása, megértés; tudástranszfer; képességek fejlesztése, taneszközök típusai és alkalmazásuk a szaktárgyak oktatásában

- **Ismeretek elsajátítása és a megértés folyamata**
    - A modern kognitív pszichológia és oktatáselmélet a tudást két fő komponensre osztja: az ismeret jellegű, ténybeli tudást **deklaratív (vagy propozicionális) tudásnak**, míg a képesség jellegű, folyamatokra vonatkozó tudást **procedurális tudásnak** nevezi.
    - **A megértés (kognitív sémák)**: Az emberi elme az információkat nem elszigetelten, hanem hálózatokba, úgynevezett kognitív sémákba és mentális modellekbe szervezve tárolja. A megértés az a folyamat, amikor a tanuló az új információt képes beilleszteni a már meglévő tudásrendszerébe, vagyis kapcsolatot teremt az új és a régi tudás között. 
    - A nem megfelelően, megértés nélkül megtanult (bemagolt) ismeretek elszigetelt, "tehetetlen ballasztként" jelennek meg, ami a tanuló számára életszerű helyzetekben használhatatlan.
    - **Tévképzetek és fogalmi váltás**: A gyerekek a hétköznapi tapasztalataik alapján is építenek sémákat (naiv elméleteket), amelyek gyakran ellentmondanak a tudományos tényeknek. Ezeket **tévképzeteknek (misconceptions)** nevezzük. A sikeres tanulás (fogalmi váltás) lényegében az, amikor a pedagógus ezeket a tévképzeteket a gyerekek kognitív struktúrájából eltávolítja, és megfelelő szakértői, tudományos koncepciókkal helyettesíti.
    - **A megértés szintjei**: Különbséget tehetünk a csak az iskolai feladatmegoldásban működő *skolasztikus megértés*, és az adott tudományág fogalmi rendszerének átlátását bizonyító *diszciplináris megértés* között. A pedagógus célja a **megértést elősegítő tanítás (teaching for understanding)** megvalósítása, amit például a tananyag többszörös kontextusba helyezésével, a gyakorlati és tudományos példák összekapcsolásával érhet el.

- **A tudástranszfer (Az ismeretek alkalmazása)**
    - A transzfer a megszerzett tudás **új, a tanulásitól eltérő helyzetekben (új tartalmakon, kontextusban) való alkalmazásának képessége**.
    - Bár az iskolai oktatás nagymértékben épít a transzferre, a kísérletek rávilágítottak, hogy a tudás átvitele **nem automatikus**. A tanulók iskolai tudása sokszor "kompartmentalizált", elszigetelt marad a hétköznapi élettől.
    - **A transzfer modern felfogása**: A klasszikus direkt átvitel helyett a kutatók (pl. Bransford és Schwartz) a transzfert ma már egyfajta **felkészültségként a jövőbeni tanulásra (Preparation for Future Learning - PFL)** értelmezik. Eszerint az előzetes, jól strukturált tudás elsősorban az új problémák gyorsabb megértésében és az új megoldási módszerek felfedezésében segít.
    - Annak érdekében, hogy a diákok képesek legyenek a transzferre, kifejezetten a "transzfer érdekében történő tanításra" (teaching for transfer) van szükség.

- **Képességek fejlesztése: Modellek és iskolai kísérletek**
    - A gondolkodás fejlesztésének két fő irányzatát különböztetjük meg: a direkt (tartalomtól független) és az infúziós (tartalomba ágyazott) módszereket.
    - **Direkt, tartalomtól független módszerek**: Ezek a programok önálló tréningként, tantárgyaktól elszigetelten fejlesztik a gondolkodást.
        *   *CoRT program (Edward de Bono)*: Egyszerű, gyakorlatias gondolkodási folyamatokat tanít közvetlenül.
        *   *Instrumental Enrichment - IE (Reuven Feuerstein)*: A tanulási potenciál mérésére és a lemaradók kognitív struktúráinak módosítására fókuszál papír-ceruza feladatokkal.
        *   *Induktív gondolkodás fejlesztése (Karl Josef Klauer)*: Olyan tréning, amely a szabályszerűségek megtalálására, a hasonlóságok és különbségek felismerésére tanítja a diákokat, jelentősen növelve az intelligenciateszteken nyújtott teljesítményt.
    - **Tartalomba ágyazott képességfejlesztés (műveletbeli gazdagítás)**: Ebben az esetben a fejlesztés a meglévő iskolai tantárgyak (pl. matematika, fizika, nyelvtan) oktatási folyamatába integrálva, "beágyazva" történik. 
        *   A módszer lényege, hogy a diákok a hagyományos tananyagot olyan feladatokon keresztül sajátítják el, amelyek egyben kognitív műveleteiket (logikai, kombinatív és rendszerezési képességeiket) is aktivizálják.
        *   Kiemelkedő példája a **CASE projekt (Cognitive Acceleration through Science Education)**, amely Piaget fejlődéselméletére alapozva a természettudományos nevelés keretein belül igyekezett felgyorsítani a diákok kognitív fejlődését, rendkívüli sikerrel.

- **Taneszközök típusai és az IKT alkalmazása a szaktárgyak oktatásában**
    - A 21. századi társadalom és munkaerőpiac alapvetően új igényeket támaszt: a puszta tények memorizálása helyett a **flexibilitás, a komplex problémamegoldás, a hatékony információkezelés, a kreativitás és a csoportmunka** (21. századi készségek) váltak kulcsfontosságúvá.
    - **Az IKT integrációjának paradigmaváltása**: Az információs-kommunikációs technológiáknak az oktatás teljes területén meg kell jelenniük (kereszttantervi kompetenciaként), nem korlátozódhatnak csupán az informatika órákra. Ennek megvalósulásához azonban a puszta eszközbeszerzés kevés; a technológiának **katalizátorként** kell hatnia a pedagógiai módszertan, a tanár- és diákszerepek megújítására, nyitott tanulási környezetet teremtve.
    - **A jövő oktatásának IKT trendjei és eszközei**:
        *   **Nyílt forráskódú szoftverek (Open source)**: Ingyenesen elérhető, rugalmas keretrendszerek, amelyek mind az oktatásszervezést (pl. Moodle), mind az értékelést hatékonyabbá teszik.
        *   **Web 2.0 technológiák és közösségi hálózatok**: Az "írható web" forradalma (blogok, wikik, podcastok, YouTube, közösségi oldalak) lehetővé teszi, hogy a diákok ne csupán passzív befogadók legyenek, hanem aktívan, közösen hozzanak létre és osszanak meg tartalmakat, ezáltal támogatva az informális tanulást és a kooperációt.
        *   **Számítógép-alapú mérés és értékelés (CBT)**: Az oktatásban elengedhetetlen a gyors visszacsatolás, amelyet a számítógépes diagnosztikus és formatív mérések biztosítanak, sőt, a nagyszabású nemzetközi tesztelések (PISA, TIMSS) is egyre inkább ebbe az irányba tolódnak. 
    - **A pedagógus feladata**: Az eszközöket (pl. digitális tábla, számítógép) nem célként, hanem a tanítás-tanulás hatékonyságát növelő, a diákok aktivitását serkentő pedagógiai eszközként kell a szaktárgyak oktatásában felhasználni.

## C4. tétel: A pedagógiai folyamat tervezése

> alaptanterv, kerettanterv, pedagógiai program és helyi tanterv; tanmenet, tematikus tervezés, óravázlat, foglalkozásterv; tanulási eredmény

Magyarországon az oktatás tartalmi irányítása a rendszerváltás óta **kétpólusú tartalmi szabályozás** alapján működik, ami azt jelenti, hogy a pedagógiai folyamat tervezése során a központi és a helyi (intézményi, illetve tanári) döntések egyaránt érvényesülnek. A tervezés folyamata egymásra épülő szintekből áll: makroszintből (központi tantervek), mezoszintből (intézményi tervek), mikroszintből (tanári tervezés) és nanoszintből (egyéni tervezés).

**Központi szabályozás (Makroszint): Alaptanterv és kerettanterv**

-   **Nemzeti alaptanterv (NAT)**: Az oktatás tartalmi szabályozásának legfelsőbb, központi szintje. A NAT határozza meg a nevelés-oktatás elvi, tartalmi és szemléleti alapjait, a közvetítendő műveltség fő területeit és a kiemelt fejlesztési feladatokat. Fontos feladata a köznevelés tartalmi egységének megteremtése és az iskolák közötti átjárhatóság biztosítása. A NAT nem a napi pedagógiai gyakorlatot irányítja közvetlenül, hanem egy vázlatos műveltségi koncepciót ad. 
-   **Kerettanterv**: A tartalmi szabályozás következő szintje, amely a NAT-ban megfogalmazott célokat és értékeket a képzési szakaszok sajátosságaihoz igazodva részletezi. A kerettantervek határozzák meg az egyes iskolatípusokban a tantárgyi rendszert, a tantárgyak témaköreit és tartalmát, a követelményeket, valamint a megvalósításhoz rendelkezésre álló időkeretet. Feladatuk, hogy kijelöljék az iskolák helyi tantervének elkészítéséhez szükséges szakmai kereteket.

**Intézményi szabályozás (Mezoszint): Pedagógiai program és helyi tanterv**

-   **Pedagógiai program**: Az egyes intézmények nevelő-oktató munkáját meghatározó dokumentum. Rögzíti az intézmény szellemiségét, sajátos értékeit, céljait és alapelveit (pl. egészségfejlesztés, differenciálás), továbbá tartalmazza a helyi tantervet és a felhasznált taneszközök listáját.
-   **Helyi tanterv**: A pedagógiai program szerves része, amely a kerettantervek alapján készül el. Részletesen meghatározza az intézményben tanított tantárgyakat, azok óraszámát (óraterv), a tananyagot és a követelményeket évfolyamokra bontva, továbbá kitölti a kerettantervek által szabadon hagyott időkeretet.

**Tanári tervezés (Mikroszint)**

A tanári tervezés feladata, hogy a felsőbb szintű tantervi célokat megvalósítható tanítási-tanulási folyamattá alakítsa. A tervezés az alábbi egymásra épülő dokumentumokban testesül meg:

-   **Tanmenet**: Egy adott tantárgy adott tanulócsoportra vagy évfolyamra vonatkozó, hosszú távú (tanévre vagy félévre szóló) munkaterve. A pedagógus a tanév elején készíti el, általában táblázatos formában. Tartalmazza a tantárgy célkitűzéseit, a tananyagot, az egyes tartalmi egységek feldolgozására szánt óraszámot, a követelményrendszert és a szükséges taneszközöket.
-   **Tematikus terv (Tematikus tervezés)**: Egy-egy összefüggő tanulási-tanítási egység (témakör) részletes tanítási terve. Ez a dokumentum a témakört a céloktól az értékelésig bontja ki: meghatározza a konkrét ismereteket, képességfejlesztési célokat, a tanórák logikai sorrendjét, a fő didaktikai feladatokat, a munkaformákat, a módszereket és az ellenőrzés-értékelés módjait.
-   **Foglalkozásterv**: Részletes tervezési dokumentum (amelyre leginkább a kezdő pedagógusoknak és tanárjelölteknek van szüksége), amely rögzíti egy adott tanóra céljait, felépítését, az alkalmazott módszereket, munkaformákat és eszközöket, valamint a pedagógusi és tanulói tevékenységek tömör, időbeosztással ellátott leírását.
-   **Óravázlat**: A foglalkozástervnél rövidebb, vázlatos, forgatókönyvszerű tervezet, amely a tanítási óra konkrét feladatait, tevékenységformáit, eszközeit és időbeosztását tartalmazza, és amelyet a tapasztaltabb pedagógusok is gyakran használnak emlékeztetőként.

Ezen felül létezik a nanoszintű tervezés is, melynek dokumentuma az **egyéni fejlesztési terv**. Ez a konkrét tanuló egyéni szükségleteire, előzetes tudására építve határoz meg személyre szabott fejlesztési célokat, feladatokat és tanulási eredményeket.

**Célok, feladatok és a tanulási eredmény**

A pedagógiai folyamat tervezésekor a pedagógusnak a tantervi elvárásokat konkrét, mérhető egységekre kell bontania:
-   A **célok** általánosak, az elérendő, várt állapotot (pl. nyitottság kialakítása) jellemzik.
-   A **feladatok** a pedagógus és az iskola teendőit fogalmazzák meg a célok elérése érdekében.
-   A **követelmények** (vagy fejlesztési követelmények) a tanulókkal elsajátíttatandó ismereteket, képességeket és attitűdöket jelölik ki.

A modern pedagógiai értékelés és tervezés szempontjából a legfontosabb kategória azonban a **tanulási eredmény**. A tanulási eredmény azt írja le, hogy a tanuló *mit ismer, mit ért meg, és mit képes megcsinálni* egy tanulási folyamat sikeres lezárulása után. 
Míg a hagyományos célok sokszor általánosak, a tanulási eredménynek specifikusnak kell lennie, és a tanuló **megfigyelhető viselkedését** vagy annak produktumát kell megneveznie (pl. nem csak "ismerje meg a lexikonokat", hanem "angol-magyar online szótár segítségével egy adott szó főbb jelentéseit önállóan kikeresi"). A tanári tervezés során a tanulási eredmények pontos megfogalmazása teszi lehetővé a tanítási folyamat sikerességének (a tanulók tudásában bekövetkező változásnak) az objektív értékelését.

## C5. tétel: A tanulás támogatása, szervezése és irányítása

> a tanulás támogatása; önszabályozott tanulás; tanulóközpontú tanulási környezet; motivációelméletek, a motiváció és az érdeklődés fejlesztési lehetőségei; adaptív tanulásszervezés; nevelés-oktatási stratégiák, módszerek

- **A tanulás modern értelmezése és a tanulás támogatása**
    - A tanulás modern felfogása szerint a tanulás egy **aktív, interaktív, szándékos és önszabályozott folyamat**, amelynek eredményeként hosszan tartó, rugalmas és a gyakorlatban alkalmazható tudás jön létre.
    - A konstruktív pedagógia értelmében a tanuló nem passzív befogadója az ismereteknek, hanem a környezettel való interakciók során **aktívan konstruálja meg tudását**. 
    - A tanulás támogatásának fókuszában ma már a „tanulás tanulásának” (learning how to learn) elsajátíttatása áll, hogy a diákok képesek legyenek az egész életen át tartó tanulásra. A tanulás szociális (szituatív) megközelítése hangsúlyozza, hogy az eredményes megértés gyakran közös, megosztott tevékenység, így a **kooperatív tanulási szituációk** és a társas interakciók jelentősen növelik a tanulói teljesítményt.

- **Az önszabályozott tanulás (Self-regulated learning)**
    - **Fogalma:** Olyan komplex képességrendszer által megnyilvánuló folyamat, amelyben a tanulók a kitűzött céljaik elérése érdekében aktívan, tudatosan nyomon követik, kontrollálják és **szabályozzák kogníciójukat, motivációjukat, emóciójukat és viselkedésüket**.
    - **Átfogó tanulásmodellek:**
        - *Illeris kompetenciamodellje:* A tanulás három dimenzió (tartalom, ösztönzők, interakció) együttes működésén alapul. A tartalom a tudást és készségeket, az ösztönzők a motivációt és akaratot, az interakció pedig a szociális közeggel való kooperációt jelenti.
        - *Fink szignifikáns tanulás modellje:* Hat, egymással összefonódó kategóriát határoz meg: alapvető tudás, alkalmazás, integrálás, humán dimenzió, emóciók/motivációk gondozása, és a tanulás tanulása.
        - *Shell egyesített tanulásmodellje:* A munkamemória működését helyezi a középpontba, melynek kapacitását az előzetes tudás befolyásolja, működését pedig a motiváció és az emóciók irányítják.
    - **Tanulási stratégiák az önszabályozásban:**
        - **Kognitív stratégiák:** A tananyag rögzítését és feldolgozását segítik. Ide tartozik az *ismétlés* (információk kódolása), a *kidolgozás* (megértésre törekvés, új és régi tudás összekapcsolása), valamint a *megszervezés* (jegyzetelés, vázlatkészítés).
        - **Metakognitív stratégiák:** A gondolkodás irányítására vonatkoznak. Három fő lépésük a *tervezés* (célok kiválasztása), a *nyomon követés/monitorozás* (a figyelem fenntartása, önmagunk tesztelése), és a *szabályozás/ellenőrzés* (hibák kijavítása).
        - **Forráskezelő stratégiák:** A tanulás külső és belső környezetének menedzselése, mint például az időbeosztás, a tanulási környezet kialakítása, a kitartás fenntartása, valamint a tudatos segítségkérés.

- **Motivációelméletek és az elsajátítási motiváció**
    - A pedagógia a motivációt olyan személyiségfejlődést meghatározó tényezőnek tekinti, amely alapján döntést hozunk egy viselkedés megkezdéséről és folytatásáról.
    - A klasszikus elméletek dichotómiákban gondolkodtak (pl. sikerorientált vs. kudarckerülő, illetve intrinzik/belső vs. extrinzik/külső motiváció).
    - Az újabb kutatások középpontjában az **elsajátítási motívumok** állnak. Ezek veleszületett alapokkal bíró törekvések egy készség vagy képesség (pl. járás, olvasás) elsajátítására és begyakorlására. Megfelelő körülmények között mindaddig működnek, amíg a kihívás fennáll, és a feladat sikeres megoldása örömöt okoz.
    - A hazai és nemzetközi vizsgálatok igazolják, hogy a diákok tanulási motivációja a 3. és 6. osztály környékén **jelentős mértékben csökkenni kezd**, ami rávilágít a társas környezet fejlesztő vagy gátló szerepének fontosságára.

- **A szociális környezet hatása a motivációra és a tanulásra**
    - **A család szerepe:** A tanulási motiváció fejlődésében döntő a szülői nevelési gyakorlat. A motiváció akkor erősödik, ha a szülő kielégíti a gyermek **kompetencia-, autonómia- és kötődésszükségletét**. A leghatékonyabb fejlesztés Vigotszkij **legközelebbi fejlődési zónájában (ZPD)** történik, vagyis amikor a gyermek olyan optimális kihívást jelentő feladatokat kap, amelyeket önállóan még nem, de szülői segítséggel már meg tud oldani. A túlszabályozó (túlzott külső ösztönzés, gyakori beavatkozás) vagy következetlen szülői magatartás gyengíti a gyermek énhatékonyságát és belső motivációját.
    - **A pedagógus elvárásainak szerepe (Pygmalion-effektus):** A tanári elvárások önbeteljesítő jóslatként működnek. Ha a pedagógus (tévesen) alacsony képességűnek hisz egy diákot, kevesebb időt ad neki a válaszadásra, ritkábban dicséri, és egyszerűbb feladatokat ad neki, ami a tanuló motivációjának és teljesítményének tényleges romlásához vezet.
    - **A kortársak és az osztályközösség hatása (Nagy Hal Kis Tó hatás):** A diákok tanulási énképét az osztálytársaik teljesítményéhez való viszonyítás (társas összehasonlítás) határozza meg. Ha egy diák egy átlagos vagy gyengébb osztályban jól teljesít, énképe pozitívabb lesz ("Nagy Hal Kis Tóban"). Ugyanez a diák egy elit, kiválóan teljesítő közösségben (ahol a többiek jobbak nála) jelentős énkép- és motivációcsökkenést élhet meg.
    - **A kultúra hatása:** A motiváció kulturálisan beágyazott. Míg a nyugati kultúrákban a tanulók a sikert és kudarcot gyakran a veleszületett képességeknek tulajdonítják, a kelet-ázsiai kultúrák diákjai a teljesítményüket saját erőfeszítésük (szorgalmuk) eredményének tekintik. Bár a hazai roma tanulók motivációja sokszor gyengébbnek tűnik, a kutatások szerint ez nem a kulturális különbségből, hanem az egyidejűleg fennálló hátrányos szocioökonómiai helyzetből fakad.

- **Adaptív tanulásszervezés és nevelés-oktatási stratégiák**
    - A képességek szerinti **homogén csoportbontás (szelekció)** a kutatások szerint nem feltétlenül javítja a teljesítményt. A gyengébbekből álló ("lassan haladó") csoportokban a pedagógusok gyakran leegyszerűsített tananyagot adnak át, a memorizálásra fókuszálnak, és ritkábban fogadják el a diákok ötleteit, ami iskolaellenes attitűdhöz és a tanulási motiváció drasztikus romlásához vezet.
    - **A motiváció és az érdeklődés fejlesztésének osztálytermi módszerei:** 
        - A teljesítmény puszta osztályzása helyett a **segítő, formáló visszacsatolást (értékelést)** kell előtérbe helyezni.
        - A diákoknak lehetőséget kell adni az autonómiára: biztosítani kell számukra a saját feladatválasztást, a tanulási folyamat megtervezését és saját munkájuk önértékelését.
        - Adaptív tanulásszervezéssel olyan differenciált, személyre szóló feladatokat kell adni, amelyek **optimális kihívást** (sikerélményt, de erőfeszítést is) jelentenek, ezzel növelve a tanulók önhatékonyság-érzését.
        - Kerülni kell a túlzott versenyeztetést; helyette **kooperatív és együttműködő csoportmunkákat** kell alkalmazni, ahol a szociális és tanulási célok egyaránt megvalósulhatnak, és a diákok egymás segítésén keresztül sajátíthatják el a tananyagot.

## C6. tétel: A pedagógiai folyamatok és a tanulók értékelése

> a pedagógiai értékelés típusai (funkciói), viszonyítási alapjai; a pedagógiai értékelés módszerei, eszközei; a tanulói értékelés módszerei

- **A pedagógiai értékelés típusai (funkciói)**
    -   **Diagnosztikus értékelés:** A tanítási-tanulási folyamat (egy téma vagy tanév) elején alkalmazzák. Célja a helyzetfeltárás, a tanulók előzetes tudásának, esetleges hiányosságainak feltérképezése, amely alapul szolgál a pedagógus tervezőmunkájához.
    -   **Formatív (fejlesztő) értékelés:** A tanítási-tanulási folyamat állandó kísérője, folyamat közbeni értékelés. Célja a megerősítés, a tanulási igények meghatározása, a hibák feltárása és a diákok segítése a továbbhaladásban. Nagyon fontos jellemzője az interaktivitás: a tanulók aktív részesei a folyamatnak (pl. ön- és társértékelés révén).
    -   **Szummatív (minősítő) értékelés:** A tanulási folyamat nevezetes szakaszainak (egy téma, félév vagy tanév) befejezésekor alkalmazzák. Elsődleges célja a minősítés, azaz a diák elért tudásállapotának rögzítése és a kitűzött követelményekhez való viszonyítása. 
    -   *Pedagógiai alapelv:* Az osztálytermi gyakorlatban kiemelten fontos a fejlesztő és a minősítő értékelés egyértelmű, a diákok számára is világos szétválasztása, elkerülve azok összemosását.

- **Az értékelés viszonyítási alapjai**
    -   **Normaorientált értékelés:** A tanuló teljesítményét egy referenciacsoport (például az osztály, vagy egy országos mérés átlaga) teljesítményéhez viszonyítjuk. Ez megmutatja, hogy a diák az alsó, középső vagy felső teljesítménysávba tartozik-e, így kiválóan alkalmas rangsorolásra.
    -   **Kritériumorientált értékelés:** A tanuló teljesítményét az előre meghatározott, pontosan definiált követelményekből (tanulási eredményekből) kiindulva határozzuk meg, függetlenül a csoport többi tagjától. Segítségével megállapítható, hogy a diák milyen szinten sajátította el az anyagot, és milyen gondolkodási műveletek elvégzésére képes.
    -   **Önmagához viszonyított értékelés:** A tanuló aktuális teljesítményét a saját korábbi teljesítményéhez mérjük, figyelve az egyéni fejlődést (ez főként a fejlesztő értékelésnél bír nagy jelentőséggel). A hatékony értékelési rendszerben a tanár előre tisztázza, hogy mikor melyik viszonyítási módot alkalmazza.

- **A pedagógiai értékelés módszerei és eszközei (A mérés)**
    -  **Kérdőívek:** Elsősorban az affektív terület (motiváció, attitűdök, tanulási szokások) és a háttérváltozók (pl. családi háttér) vizsgálatára alkalmasak. Jellemzőjük, hogy nincs "helyes" vagy "helytelen" válasz, és a kitöltésük többnyire anonim.
    -   **Tesztek:** Olyan mérőeszközök, amelyeknek egyértelműen kiértékelhető megoldásuk van, főként a kognitív (ismeret- és képességjellegű) tudást mérik, eredményük pedig pontokban kifejezhető, számszerűsíthető (kvantifikálható).
        -   *Tesztek típusai mérési cél szerint:* A **diagnosztikus tesztek** egy tudásterületet próbálnak teljesen lefedni, hogy feladatonként/itemenként mutassák meg, mit tud a diák és mit nem. A **szummatív tesztek** (pl. egy érettségi) csak mintavételeznek a tananyagból, és a feladatok nehézsége alapján elsősorban minősítésre szolgálnak.
        -   *Feladattípusok:* A tesztek állhatnak **zárt végű** (feleletválasztó, pl. alternatív vagy többszörös választás), ami a felismerést méri, és **nyílt végű** (feleletalkotó, pl. rövid válasz, esszé) feladatokból, amelyek a kapcsolást, kivitelezést és értelmezést mérik.
    -   **A mérőeszközök jóságmutatói:** Ahhoz, hogy a mérési hiba torzító hatását csökkentsük, a teszteknek három kritériumnak kell megfelelniük:
        -   *Objektivitás:* A teszteredmény független az értékelő, javító személytől.
        -   *Reliabilitás (Megbízhatóság):* A mérés pontosságát, következetességét jelzi (például minél több itemből áll egy teszt, annál megbízhatóbb).
        -   *Validitás (Érvényesség):* A teszt valóban azt a tudást méri-e, aminek a mérésére létrehozták (pl. egy matematika teszten ne a tanuló helyesírását pontozzuk).

- **A tanulói értékelés módszerei a gyakorlatban**
    - A diákok értékelését aszerint is csoportosíthatjuk, hogy ki végzi azt: beszélhetünk **belső értékelésről** (amikor a teljesítmény létrehozásában részt vevő tanár és diák értékel a saját céljaik alapján) és **külső értékelésről** (amikor független értékelők egy magasabb szintű elvárásrendszerhez, pl. országos méréshez viszonyítanak). A mindennapi módszerek a következők:

    -   **Osztályozás:** Elsődleges (szummatív) funkciója a diák előrehaladásának adminisztratív dokumentálása. Gyakori probléma (diszfunkció), hogy a pedagógusok az osztályzást motiválásra vagy büntetésre használják. Ilyenkor a jegy már nem a tiszta tudást, hanem a diák szorgalmát, magatartását vagy személyiségét is tükrözi, ami rontja az értékelés validitását.
    -   **Szöveges értékelés:** Bevezetése azért fontos, mert megelőzi, hogy (különösen az alsóbb évfolyamokon) a tanuló az érdemjegyet a saját személyisége értékeként fogja fel. A hatékony *szöveges fejlesztő értékelés* tartalmában komplex: először a pozitívumokat emeli ki, majd rámutat a hiányosságokra, végül konkrét javaslatokat fogalmaz meg a továbblépésre.
    -   **Ön- és társértékelés:** A fejlesztő (formatív) értékelés alapköve. Ahhoz, hogy a diákok reálisan, és ne alul- vagy felülértékelve ítéljék meg saját vagy társuk munkáját, a tanárnak előre meg kell határoznia és tisztáznia kell az egyértelmű értékelési szempontrendszert.
    -   **Portfólió:** Olyan célirányos dokumentumgyűjtemény (és a hozzá fűzött tanulói önreflexiók összessége), amely bemutatja a diák egy adott területen tett erőfeszítéseit, folyamatos fejlődését és eredményeit az idő múlásával.
    -   **Vizsgák:** Előre meghirdetett követelmények és tisztázott módszerek szerint lebonyolított szummatív eljárások, melyek célja a rögzült tudás mérése. A vizsga lehet belső (pl. egy iskolai szintfelmérő, amit a helyi tanárok állítanak össze és javítanak), vagy külső (pl. az emelt szintű érettségi vagy a nyelvvizsga, ahol központi a feladatsor és külső bizottság értékel). Az írásbeli produktumok (pl. esszék) értékelésénél kiemelten fontos a részletes, kötött javítókulcs használata az objektivitás biztosítása érdekében.

## C7. tétel: Kommunikáció, szakmai együttműködés és pályaidentitás

> a tanári szerep értelmezési keretei; a pedagógiai kommunikáció főbb sajátosságai; pedagógusetika: jogi és a pedagógiai normativitás, etikai helyzetek kezelése (tapasztalatok, lehetőségek és korlátok)

- **A tanári szerep értelmezési keretei és a szociális befolyásolás**
    - A szerep a társadalom által elvárt viselkedés az adott helyzet kontextusában, amely egy meghatározott státuszhoz kapcsolódik. A tanárok személyisége nagymértékben konzisztens ezzel a szereppel; vagy azért választják a pályát, mert személyiségük eleve illik hozzá, vagy a szerep formálja azzá a személyiségüket. A "jó tanár" elfogadó, nagylelkű, érzelmileg stabil, és a büntetés helyett a pozitív oldalakra fókuszál.
    - Az óvoda és az iskola **másodlagos szocializációs színtér**. Ellentétben a családdal, itt a tanár-diák viszony formális szerkezete nagy részben kizárja az intimitást és a spontaneitást.
    - **A pedagógus befolyásolási forrásai (Szociális erő)**:
        1. *Kényszerítő erő*: A büntetés képessége.
        2. *Jutalmazó erő*: A pozitív megerősítés képessége.
        3. *Legitim (törvényes) erő*: A diák elismeri, hogy a tanárnak joga van irányítani, neki pedig kötelessége engedelmeskedni.
        4. *Vonatkoztatási (referens) erő*: A diák azonosul a tanárral, hasonlítani akar rá.
        5. *Szakértői erő*: A tanár kompetenciájának, tudásának elismerése.
    - **A befolyásolás szintjei (Kelman elmélete)**:
        - *Behódolás*: A diák csak azért engedelmeskedik (pl. kényszerítő vagy jutalmazó erő hatására), hogy elkerülje a büntetést vagy megkapja a jutalmat. Csak a tanár jelenlétében működik.
        - *Azonosulás (Identifikáció)*: A diák a tanár vonzó szerepe miatt veszi át a viselkedést, mert az beépül az énképébe.
        - *Interiorizáció (Belsővé tétel)*: A legmagasabb szint. A tanár által közvetített értékek beépülnek a diák saját értékrendjébe. Ezt csak a hiteles, "szavahihető", megbízható és szakértő tanár képes elérni.

- **A pedagógiai kommunikáció főbb sajátosságai**
    - **Egyenlőtlen (aszimmetrikus) viszony**: A pedagógiai szituáció hatalmi szempontból egyenlőtlen, komplementer kapcsolat. A felnőtt (a tanár) mindig fölényben van a gyerekkel szemben. 
    - **A cél a megváltoztatás**: A pedagógiai kommunikáció célja egyrészt az ismeretátadás (tanulás), másrészt a tanuló személyiségének és viselkedésének formálása, hogy zökkenőmentesen illeszkedjen a társadalmi normákhoz.
    - **Kongruencia és hitelesség**: A hatékony kommunikáció elengedhetetlen feltétele a pedagógus kongruenciája, azaz a szavainak, cselekedeteinek és nem verbális (metakommunikatív) jelzéseinek teljes összhangja. Az inkongruens, "hátsó gondolatokkal" operáló (manipulatív) tanár hiteltelenné válik. A diákok elsősorban a metakommunikatív üzeneteket fogják fel, így az őszinte, nyílt kommunikáció teszi a tanárt megfelelő identifikációs (azonosulási) mintává.
    - **Empátia (Beleélő megértés)**: A gyerekek életkoronként eltérő kódokban mozognak, beszélnek és fejezik ki feszültségeiket (pl. a kisgyerekek főleg nem verbálisan). A jó pedagógus bele tudja élni magát a diák lelkiállapotába, megérti a rejtett üzeneteket és a rendbontás "célmomentumát" (pl. hogy a zavaró viselkedés valójában a kortárscsoportnak szóló erődemonstráció, vagy otthoni feszültség levezetése).
    - **Hatékony tanári kommunikáció a gyakorlatban**: A kiváló tanár optimalizálja az időt, folyamatosan követi az osztály reakcióit, non-verbális eszközökkel (pl. szemkontaktus, térközszabályozás) előzi meg a rendbontást. Kiemelt szerepe van a **pozitív megerősítésnek**, valamint a **konstruktív visszajelentésnek (feedback)**, amely támpontot ad a diáknak a fejlődéshez (pl. egy rávezető kérdés formájában).

- **Pedagógusetika: jogi és pedagógiai normativitás, etikai helyzetek kezelése** *(Külső tudásbázis és a szerepelmélet alapján)*
    - **Jogi normativitás**: A tanári szakmát szigorú jogszabályi keretek (pl. Köznevelési Törvény, Alaptörvény) határozzák meg. Ide tartozik a gyermek mindenek felett álló érdekének képviselete, az egyenlő bánásmód (diszkrimináció tilalma), az értékelés objektivitásának kötelessége, valamint a tanulók személyes adatainak védelme (titoktartási kötelezettség).
    - **Pedagógiai és etikai normativitás**: A jogi szabályozáson túl a tanári pályaidentitás része a Nemzeti Pedagógus Kar Etikai Kódexe, amely morális iránymutatást ad. Ide tartozik a *pedagógiai tapintat* (a diák személyiségének, méltóságának tiszteletben tartása még a fegyelmezés során is), a kollégákkal való lojális szakmai együttműködés, és a példamutató magatartás (a tanár mint modell).
    - **Etikai helyzetek és dilemmák kezelése**:
        - *Hatalommal való visszaélés elkerülése*: Mivel az iskola alá-fölérendelt viszonyrendszer, a tanárnak ügyelnie kell arra, hogy a szankcionálási (büntető) jogkörét ne használja megtorlásra vagy a diák megalázására. A jó pedagógus a formális büntetések helyett kommunikációs eszközökkel szabályoz.
        - *Titoktartás vs. Segítségnyújtás*: Ha a diák bizalmas információt oszt meg a tanárral (pl. családi bántalmazásról), a pedagógus dilemmába kerülhet a titoktartás és a gyermekvédelmi jelzőrendszer értesítésének kötelezettsége között. A jog és az etika ilyenkor a gyermek fizikai és lelki épségének védelmét (a jelzést) írja elő, de ezt a diákkal is transzparensen, empatikusan kell kommunikálni.
        - *Szerepkonfliktusok*: Gyakran előfordul, hogy az iskola formális, merev elvárásai és a diák egyéni, pszichológiai szükségletei ütköznek. A tanár ilyenkor etikai kihívással néz szembe: végrehajtó hivatalnokként, vagy segítő emberként lépjen-e fel. Az identitásában stabil, hatékony tanár képes ezt a konfliktust az osztálytermi klíma és az empátia javára feloldani.

## C8. tétel: Autonómia és felelősségvállalás

> az iskola mint szervezet, a szervezet jellemzői; autonómia; engedelmeskedés a hatalomnak; a nevelőtestület mint csoport

- **Az iskola mint szervezet és a szervezet jellemzői**
    - Egy tanár sosem elszigetelten dolgozik, hanem egy intézmény, egy kollektíva tagjaként, ahol nevelési-oktatási céljait csak a kollégáival együttműködve valósíthatja meg.
    - Az iskola szociológiai és pszichológiai értelemben is **szervezetnek** tekinthető, mivel rendelkezik a szervezetek alapvető ismérveivel:
        - Van egy átfogó, közös célja (az oktatás és nevelés), amelynek érdekében működik.
        - Tagjai között munka- és felelősségmegosztás van, munkájukat összehangoltan végzik.
        - Különböző, jól definiált szerepek (pl. szaktanár, munkaközösség-vezető, igazgató) alakulnak ki benne.
        - Felépítésében hierarchikus viszonyok (beosztottak és vezetők) figyelhetők meg.
    - **Formális és informális működés**: Az iskola formális (hivatalos) működését a törvények mellett az intézményi dokumentumok (Szervezeti és Működési Szabályzat - SZMSZ, pedagógiai program, házirend) szabályozzák, amelyek megteremtik a stabil működés kereteit Ezt azonban mindig kiegészíti az informális működés, hiszen az emberi, személyközi kapcsolatok, valamint a szerepek egyéni értelmezései (például, hogy egy tanár miként fogja fel az osztályfőnöki feladatait) jelentősen befolyásolják a mindennapi gyakorlatot.

- **A nevelőtestület mint csoport**
    - Az iskola céljainak megvalósításáért felelős nevelőtestület egy **viszonylag állandó formális csoport**, amelyet hivatalosan az igazgató vezet. 
    - Mivel csoportról van szó, a tantestületben is érvényesülnek a szociálpszichológiai csoportdinamikai törvényszerűségek: kialakulnak a belső normák, a szerepek, az informális viszonyok és a konfliktusok (például egy vezetőváltás során jelentős feszültségek és szembenállások jöhetnek létre a tagok között)
    - A pedagógusok iskolai szervezetben mutatott motivációját és felelősségvállalását nemcsak az anyagi juttatások határozzák meg. A munkakedvet és az intézmény iránti elkötelezettséget nagymértékben befolyásolja a vezetővel és a kollégákkal való jó emberi kapcsolat, a szakmai fejlődés támogatása, az erkölcsi elismerés, és kiemelten a **szakmai autonómia** (például a taneszközök és módszerek szabad megválasztásának lehetősége). Ugyanígy a kihívást, nagyobb felelősséget jelentő feladatokkal (pl. tananyagfejlesztés, innovációk) való megbízás is növeli a tanárok bevonódását.

- **Engedelmeskedés a hatalomnak: A tanári tekintély és a hatalom problémái**
    - Az iskolai nevelés egyik legkritikusabb pontja az a jellemzően aszimmetrikus (alá-fölérendelt) viszony, amely a tanár és a diák között fennáll. 
    - **Engedelmesség (Behódolás)**: A szociálpszichológiai laboratóriumi kísérletek (pl. Milgram-kísérlet) bebizonyították, hogy a tekintélynek való engedelmeskedést növeli a helyzet ideológiai igazolása, a természetes döntési pontok hiánya, a szociális normák és az állandó felügyelet megléte Az iskolában a kizárólag jutalmazásra és büntetésre épülő autokratikus tanári hatalom sokszor csak *behódolást* eredményez, amely csak addig tart, amíg a tanár (a felügyelet) jelen van
    - **A hatalom és a tekintély átalakulása**: Míg a kisiskolásoknál a tanári pozícióból (hatalomból) fakadó tekintély még erős, a diákok életkorának növekedésével (serdülőkorban) a függőség és a hatalmon alapuló tekintély ereje fokozatosan csökken.
    - A modern oktatásban a hatalomból fakadó, kikényszerített engedelmesség helyébe a személyes kvalitások, a **kölcsönös tisztelet és a szaktudás elismeréséből fakadó tekintélynek** kell lépnie. A serdülők már elvárják, hogy a tanár ne pusztán uralkodni akarjon felettük, hanem megértő, segítő (autonómiát támogató) attitűddel forduljon feléjük.
    - Számolni kell a **reaktancia** (a befolyásolásnak, hatalomnak való ellenállás) jelenségével is: ha egy diák úgy érzi, hogy a tanár indokolatlanul korlátozza a személyes szabadságát (például diktatórikus szabályokkal), akkor puszta ellenállásból is megszegheti azokat, hogy helyreállítsa az autonómiáját.

- **Autonómia és felelősségvállalás a tanulói csoportokban**
    - Az iskola feladata, hogy a diákokban a külső kontrollt (a büntetéstől való félelmet) fokozatosan felváltsa a **belső kontroll** és az autonóm felelősségvállalás. 
    - Az iskolai helyzetekben a belső kontroll attitűdöt és az önállóságot a szabályok diákokkal közös kialakításával, a helyzetek kiszámíthatóságának (bejósolhatóságának) növelésével, valamint komoly, felelősségvállalást igénylő feladatok adásával lehet a leghatékonyabban erősíteni.
    - **Felelősségvállalás hiánya (Egyéniségvesztés)**: Csoportos helyzetekben, különösen tanári felügyelet nélkül, a diákok hajlamosak az *egyéniségvesztésre* és a *társas lazsálásra*. Mivel a felelősség megoszlik a csoport tagjai között, a tanulók olyan normaszegő, felelőtlen cselekedeteket (pl. rongálás, gyengébbek bántalmazása, lógás) is végrehajthatnak, amelyeket egyedül sosem tennének meg 
    - **A pedagógus feladata**: Ezt a csoportos felelősséghárítást nem az állandó, merev felügyelettel és kényszerrel lehet a legjobban kezelni, hanem az **egyéni felelősség fokozásával**, a személyes emberi kapcsolatok építésével, valamint a csoportnormák tudatos, közös (demokratikus) formálásával.

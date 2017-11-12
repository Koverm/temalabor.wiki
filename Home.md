2-3 hét

A listából az alábbi repot választottam, hogy azzal dolgozzak tovább: https://github.com/pedrovgs/Algorithms.
Sikeresen fork-oltam, majd megnyitottam intelliJ segítségével. Lefuttattam a teszteket, mind sikeres volt.


 A tesztek szerintem jó felépítésűek voltak, volt hozzájuk before rész írva.
Magamtól írtam teszteket a Factorial osztályhoz, a DivideUsingSubstraction osztályhoz és a SquerRoot osztályhoz. A többi tesztet példaként felhasználva ez viszonylag könnyedén ment. 
Miután megnéztem interneten, hogyan kell lefuttattam a teszteket és megnéztem, a kód mekkora részét tesztelik. A lefedettség elég magas volt, de sikerült még így is javítani rajta.
Hozzáadtam egy új tesztosztályt ami a helloworld kiírást teszteli, ez elég érdekes volt, hogy tudom megnézni mi került kiírásra. A MoveZeroesInArraYTest-hez és a GoThroughMatrixInSpiralTest-hez adtam még hozzá egy új teszteseteket. 

|  | Lefedett osztályok   |  Lefedett metódusok |  Lefedett sorok                                                                                                                                                                                                                                                                                                                                                                                                        |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|---------|
| Előtte  | 97% (87/89) | 97% (270/277) | 97% (1676/1713)                                                                                                                                                                                                                                                                                                                                                                                     |
| Utána       | 98% (88/89) | 98% (272/277) | 98% (1693/1713)                                                                                                                                                                                                                                                                                                                                                                                                     |

Kipróbáltam a @Before és az @After működését is. A @BeforeClass és az @AfterClass működését nem, viszont utána néztem, mikor használjuk őket. Ezek csak egyszer futnak le, olyankor lehet rá szükség, mikor valami számításigényes feladatot akarunk használni és sok tesztünk van.

4 hét.

Az eredeti projektemet nem találtam alkalmasnak a feladat elvégzésére, így ezen dolgoztam: https://github.com/FTSRG/swsv-labs/tree/master/development-testing/hu.bme.mit.spaceship.

A feladatom az volt, hogy mockito (http://site.mockito.org/) segítségével írjak izolált teszteket. A mockito-t több módon is próbáltam hozzáadni a projektemhez, de nem sikerült működére bírnom. Utána olvasva rájöttem, hogy nekem nem a core, hanem az all verzióra van szükségem, így azt hozzáadtam a projekthez maven könyvtárként. Innentől kezdve tudtam használni a mockito funkcióit. 
A tesztelendő osztály egy űrhajó volt, ami rakétákat tudott kilőni két rakétatárolóból. A rakétatárolók működését szimuláltam a mockito segítségével, így a tesztek során azok biztosan úgy működtek, ahogyan szerettem volna. Az űrhajóban azonban nem tudtam lecserélni a rakétatárakat, ugyanis azok private attribútumok voltak.  Megváltoztattam őket protected-re és létrehoztam egy TestShip osztályt, ami a tesztelendő űrhajóból származott. Az új osztályom rendelkezett egy metódussal, ami beállította a kívánt rakétatárolókat az osztályhoz.

Mockito segítségével be tudtam állítani, mi legyen egy-egy függvény kívánt visszatérési értéke, ha meghívásra kerülnek. Ezt a when(mockolt osztály.függvény).thenReturn(kívánt visszatérési érték); alakban tudtam megtenni. Azt a funkciót, ami megmondja egy adott eljárás milyen argumentummal lett meghívva nem próbáltam ki, mert nem volt rá szükség a feladatom megoldásához.

Randoop (https://randoop.github.io/randoop/)

A randoop nevű programot próbáltam ki, melynek lényege, hogy automatikusan generál teszteseteket a kívánt osztályokhoz. Futni és telepíteni a programot a manual-ja (https://randoop.github.io/randoop/manual/index.html) alapján próbáltam. A telepítés nem volt nehéz, lényegében csak ki kellett csomagolni a fájlt, amit letöltöttem. A futtatással több gondom is volt. Először rá kellett jönnöm, hogy a leírás Linuxhoz van és Windows-on van kisebb eltérés, az elérési utakat; kell, hogy elválassza és nem :. Ezután ; miatt a parancssor két utasításnak értelmezte, amit beírtam, ezt javítottam idézőjelek használatával. Ezután arra kellett rájönnöm, hogy csak úgy tudom futtatni a teszteket, ha az eredeti package struktúrában vannak. Egy python kóde segítségével kilistáztam a mappaszerkezetet, amiben a lefordított tesztelendő osztályok voltak. A futtatáshoz még hozzá kellett adnom a Path-oz a jdk-t, így már sikerült teszteket generálnom.
A teszteket, egy már korábban is használt projekten (https://github.com/pedrovgs/Algorithms) , futtattam.
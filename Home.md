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


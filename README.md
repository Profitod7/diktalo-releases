# Diktáló 0.1.9

**[Letöltés és telepítési útmutató](https://diktalo.profitod.hu/)**

| Számítógép | Telepítő |
| --- | --- |
| Windows 11, ARM-alapú processzor, például Snapdragon | [Windows ARM64](https://github.com/Profitod7/diktalo-releases/releases/download/v0.1.9/Diktalo-Windows-arm64-0.1.9-preview.exe) |
| Windows 10 vagy 11, 64 bites Intel vagy AMD | [Windows x64](https://github.com/Profitod7/diktalo-releases/releases/download/v0.1.9/Diktalo-Windows-x64-0.1.9-preview.exe) |
| Apple chipes Mac, macOS 14 vagy újabb | [Mac](https://github.com/Profitod7/diktalo-releases/releases/download/v0.1.9/Diktalo-Mac-0.1.9.dmg) |

## Gyorsabb kezdés és befejezés

Az előtöltött Diktáló indításkor felkészül a felismerésre. A mikrofon csak diktáláskor kapcsol be. Bekapcsolt folyamatos feldolgozással és előtöltéssel a rövid mondat átírása már a záró csendben elkezdődhet. Ha folytatod, a program az új hangot is feldolgozza. A kész szöveg csak a gomb felengedése után kerül a mezőbe.

A Windows ARM64 és x64 telepítők új, processzorhoz igazított gyorsítást tartalmaznak. A támogatott gépeken a Diktáló automatikusan kipróbálja a Vulkan grafikus gyorsítást. Ha a grafikus motor hibát jelez, a helyi processzor folytatja a munkát.

## Felismerési módok

Macen a **Továbbiak**, Windowson a **Beállítások** alatt válassz felismerési módot.

- **Automatikus** az alapbeállítás. A rövid üzenetekhez a felvétel hosszához igazítja a feldolgozást.
- **Gyors** rövid üzeneteknél szűkebb időablakkal dolgozik. Az átirat eltérhet. Ellenőrizd a neveket, dátumokat és összegeket.
- **Pontos** minden hangrészhez a korábbi teljes időablakot használja.

A gyorsított módok bizonytalan, üres vagy ismétlődő eredménynél egyszer újra feldolgozhatják a hangot. Ez több időbe telhet. Egy másodpercnél rövidebb várakozás nem minden gépen és mondatnál érhető el. A feldolgozás helyben történik. Az első indítás, a hosszabb szünet nélküli beszéd és a célprogram is befolyásolja a sebességet.

Az előtöltött motor legfeljebb 15 percig marad készenlétben az utolsó átírás után. A használati adatoknál az átírás és a célmező észlelt változása külön látszik, ha az alkalmazás jelzi a változást. A hiányzó mérés önmagában nem jelent sikertelen beillesztést. A Diktáló nem olvassa ki a mező tartalmát.

Macen bekapcsolhatod az egyszeri próbát gépi hanggal. Egy percen belül kattints egy üres mezőbe és használd a gyorsbillentyűt. A próba nem számít bele a statisztikába. A beillesztett szöveget ellenőrzés után töröld.

A tízperces diktálás, a szünetekben végzett feldolgozás, a saját szótár és a kézi F8-as helyreállítás továbbra is elérhető. A szótár új alakokkal bővült a magyar időpontokhoz és gyakori márkanevekhez.

## Mért eredmények

Az egy másodperces célt nem sikerült minden esetben elérni. Az alábbi próba 52 magyar gépi mondattal, Apple M4-es Macen, Gyors módban, a felismerő bemelegítése után készült. A mért idő a felengedéstől az átiratig tart. A célmező frissítése további időt igényelhet.

| A hang lejátszása valós időben | Medián | 1 másodperc alatt | 90. percentilis |
| --- | ---: | ---: | ---: |
| Hozzáadott csend nélkül | 530 ms | 46/52 | 1592 ms |
| 450 ms csenddel, a gomb felengedése előtt | 430 ms | 50/52 | 560 ms |

A második sorban a 450 ms csend megelőzi a mérést. Ezt is beleszámítva 46 átirat készült el egy másodpercen belül. Mindkét próbában 46 mondat egyezett az elvárt szöveggel kisbetűsítés, az írásjelek elhagyása és a számformátumok egységesítése után. A gépi hang nem mutatja meg, hogyan működik a felismerés minden beszélőnél vagy háttérzajban.

A [két natív Windows-próba](https://github.com/Profitod7/diktalo-releases/actions/runs/49270582869) ellenőrizte a telepítést, a javítást, a felület indulását, a frissítési aláírást és a helyi felismerést. A 6,42 másodperces magyar gépi hang feldolgozása a következő ideig tartott, előtöltött motorral, processzoron.

| Windows-tesztgép | Automatikus | Gyors | Pontos |
| --- | ---: | ---: | ---: |
| ARM64 | 6,84 s | 4,83 s | 13,42 s |
| x64 | 7,13 s | 6,67 s | 13,11 s |

A hat különálló rövid eSpeak NG-mondatból mindkét gépen három egyezett az elvárt szöveggel. Mind a hat átírás egy másodpercnél tovább tartott. A Mac és a Windows eltérő géphangot és mintákat használt. A Windows grafikus gyorsításának sebességét fizikai gépen még ellenőrizni kell. Az üzenetet elküldés előtt olvasd át, különösen a neveket, dátumokat és a tagadást.

## Windows

A Gépházban válaszd a Rendszer, majd a Névjegy menüpontot. A Rendszer típusa sor mutatja, melyik telepítőre van szükséged. Ha ARM-os gépen korábban az x64-es változatot használtad, lépj ki belőle, majd a 0.1.9-es ARM64-telepítőt indítsd el. A 0.1.8 a saját mappájában marad. Az új programot a 0.1.9-es parancsikonnal indítsd.

A telepítő újrafuttatáskor ellenőrzi a meglévő fájlokat. Hiányos mappa esetén javítást ajánl és megőrzi az előző mappát. Írási hiba esetén kiírja a Windows hibakódját. Az x64-es csomag a támogatott processzorokon automatikusan a gyorsított felismerőt választja.

A Mac-változathoz igazított felületen állítható a bal vagy jobb Ctrl, az előtöltés, a hosszabb diktálások szüneteinél induló feldolgozás és a szótár használata. Az átirat a gomb felengedése után egyben kerül a mezőbe.

1. A varázslóban válaszd ki a mikrofont és a Ctrl gombot. Kattints a Tovább gombra. Próbáld ki a **Próbadiktálás** és a **Leállítás** gombbal.
2. Kapcsold be a **Diktálás más alkalmazásokban** lehetőséget, majd kattints a Befejezésre. A Diktáló megjegyzi ezt a kapcsolót. A kis méret gombbal az értesítési területre helyezheted, az X bezárja.
3. Kattints egy üres Jegyzettömb-dokumentumba. Tartsd nyomva a kiválasztott Ctrl gombot, majd a kék sáv után beszélj. Közben ne mozgasd az egeret. Engedd fel a gombot, és várd meg az átírást.

A program a célalkalmazás által elérhetővé tett szerkesztőbe tud írni. Az üzenetet mindig te küldöd el. Az automatizált próbák gépi magyar hangmintát használnak. A saját mikrofont és az egyes chatprogramok szerkesztőjét külön próbáld ki.

## Mac

A DMG megnyitása után húzd a Diktalo alkalmazást az Applications mappába. Indítsd el onnan. Frissítésnél lépj ki a korábbi példányból, és az eredeti helyére másold az újat. A meglévő gyorsbillentyű megmarad. A macOS újra kérheti a mikrofont és a Kisegítő lehetőségeket. Ez utóbbi más alkalmazások felületéhez is hozzáférést biztosít.

## Választható automatikus letöltés

A 0.1.7-es kiadástól a Mac menüsorában vagy a Windows főablakában engedélyezheted a napi verzióellenőrzést és az új telepítő letöltését. Alapból ki van kapcsolva. A telepítést a Letöltések mappából te indíthatod el. A felismerés továbbra is offline fut.

A Mac-alkalmazás tesztaláírással, Apple-hitelesítés nélkül készült. A Windows-próbaverziók kiadói aláírás nélkül érhetők el. A frissítési jegyzék külön aláírása a fájl épségének ellenőrzésére szolgál. Ellenőrizd az eredetet és a [SHA-256 összegeket](https://github.com/Profitod7/diktalo-releases/releases/download/v0.1.9/SHA256SUMS-0.1.9.txt). Ha a rendszer veszélyesnek vagy sérültnek jelzi a fájlt, ne indítsd el, és hagyd bekapcsolva a számítógép védelmét.

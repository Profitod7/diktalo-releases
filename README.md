# Diktáló 0.1.7

**[Letöltés és telepítési útmutató](https://diktalo.profitod.hu/)**

| Számítógép | Telepítő |
| --- | --- |
| Windows 11, ARM-alapú processzor, például Snapdragon | [Windows ARM64](https://github.com/Profitod7/diktalo-releases/releases/download/v0.1.7/Diktalo-Windows-arm64-0.1.7-preview.exe) |
| Windows 10 vagy 11, 64 bites Intel vagy AMD | [Windows x64](https://github.com/Profitod7/diktalo-releases/releases/download/v0.1.7/Diktalo-Windows-x64-0.1.7-preview.exe) |
| Apple chipes Mac, macOS 14 vagy újabb | [Mac](https://github.com/Profitod7/diktalo-releases/releases/download/v0.1.7/Diktalo-Mac-0.1.7.dmg) |

## Újdonságok

- Tízperces diktálás. Az utolsó 30 másodpercben visszaszámlálás látszik, a végén a program megkezdi a befejező átírást. Az Esc a teljes felvételt elveti.
- Előtöltésnél a következő diktálásra legfeljebb három percig készül a felismerő. Az utolsó átírás ideje a használati adatoknál látszik.
- Ha egy megszakadt diktálásból már elkészültek részletek, ellenőrizd az előnézetet. Ha a Diktáló felajánlja az F8-at, hagyd nyitva az előnézetet, kattints a megfelelő mezőbe, és a hiányzó szöveget öt percen belül beillesztheted. Macen szükség lehet az Fn + F8 billentyűkre. Előbb győződj meg róla, hogy nem írtad-e már be a mondatot.
- A Szótárban megadhatsz egy feltételt is. A „profitot = Profitod | márka” szabály csak akkor javít, ha a „márka” szó is elhangzik az átiratban. Macen a három résznek külön mezője van.
- Beállíthatod a mikrofont és az automatikus indítást. Macen a Továbbiak gombbal, Windowson a varázsló végén a Beállítások gombbal éred el a nullázható statisztikát és az előzményeket. A becsült időnyereség 40 szó/perces gépeléssel számol.
- Az előzmények alapból ki vannak kapcsolva. Ha engedélyezed, legfeljebb 20 átirat marad a memóriában kilépésig, zárolásig vagy alvásig. A hangot a program nem menti.

## Windows

A Gépházban válaszd a Rendszer, majd a Névjegy menüpontot. A Rendszer típusa sor mutatja, melyik telepítőre van szükséged. Ha ARM-os gépen korábban az x64-es változatot használtad, lépj ki belőle, majd a 0.1.7-es ARM64-telepítőt indítsd el. A 0.1.6 a saját mappájában marad. Az új programot a 0.1.7-es parancsikonnal indítsd.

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

A Mac-alkalmazás tesztaláírással, Apple-hitelesítés nélkül készült. A Windows-próbaverziók kiadói aláírás nélkül érhetők el. A frissítési jegyzék külön aláírása a fájl épségének ellenőrzésére szolgál. Ellenőrizd az eredetet és a [SHA-256 összegeket](https://github.com/Profitod7/diktalo-releases/releases/download/v0.1.7/SHA256SUMS-0.1.7.txt). Ha a rendszer veszélyesnek vagy sérültnek jelzi a fájlt, ne indítsd el, és hagyd bekapcsolva a számítógép védelmét.

A [Windows ARM64 és x64 automatizált tesztjei](https://github.com/Profitod7/diktalo-releases/actions/runs/49136928526) sikeresen lefutottak. Ezek külön tesztmappában vizsgálták a hiányos és ismételt telepítést, az alkalmazás elindulását, az aláírás-ellenőrzést és két gépi magyar beszédminta átírását.

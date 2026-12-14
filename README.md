# Diktáló 0.1.10 Windowsra

**[Letöltés és telepítési útmutató](https://diktalo.profitod.hu/)**

| Számítógép | Telepítő |
| --- | --- |
| Windows 11, ARM-alapú processzor, például Snapdragon | [Windows ARM64 0.1.10](https://github.com/Profitod7/diktalo-releases/releases/download/v0.1.10/Diktalo-Windows-arm64-0.1.10-preview.exe) |
| Windows 10 vagy 11, 64 bites Intel vagy AMD | [Windows x64 0.1.10](https://github.com/Profitod7/diktalo-releases/releases/download/v0.1.10/Diktalo-Windows-x64-0.1.10-preview.exe) |
| Apple chipes Mac, macOS 14 vagy újabb | [Mac 0.1.9](https://github.com/Profitod7/diktalo-releases/releases/download/v0.1.9/Diktalo-Mac-0.1.9.dmg) |

## Rövid üzenetek

Az Automatikus mód a bizonytalan rövid üzenet elejére egy negyed másodpercnyi csendet illeszthet az ellenőrzéshez. Ehhez nem kell tovább nyomva tartanod a gombot. A felismerő az eredeti felvétel minden szavát megkapja. Ha az új átirat ismétlődést tartalmaz vagy a felismerő bizonytalanabb benne, megmarad az első változat.

A legutóbbi beszédrész átírási ideje mellett a CPU vagy a Vulkan felirat mutatja, melyik eszköz dolgozott. A beállítások, a szótár és a tesztablak magyar ékezeteinek megjelenítését is javítottuk.

## Próbáld ki a grafikus gyorsítást

1. A Gépházban a **Rendszer → Névjegy** alatt nézd meg a rendszer típusát. Windows 11-es ARM-alapú gépen töltsd le az ARM64 telepítőt. Lépj ki a korábbi Diktálóból, telepítsd az újat, majd a 0.1.10-es parancsikonnal indítsd el.
2. Csatlakoztasd a töltőt. A főablakban válaszd a **CPU / GPU teszt → Teszt indítása** lehetőséget. A program ugyanazt a hat beépített magyar mondatot dolgozza fel, először a processzoron, majd ha elérhető, a Vulkan grafikus eszközön. A próba néhány percig tarthat.
3. Ismételd meg a próbát. A rövidebb idő, a több egyező mondat és a kevesebb szóhiba a kedvezőbb. Ha a GPU mindkét alkalommal gyorsabb és legalább olyan pontos, hagyd üresen a **Diktálás csak processzorral** jelölőnégyzetet. Ha a CPU a jobb, pipáld be.
4. Az **Eredmény másolása** csak a mérési összesítést helyezi a vágólapra. A program nem kapcsolja be a mikrofont a méréshez, és az eredményt nem küldi el.

Ha nincs érvényes grafikus mérés, a Diktáló tovább működik a processzorral. Ellenőrizd az illesztőprogram frissítéseit a Windows Update-ben vagy a számítógép gyártójánál. [Részletes útmutató](https://diktalo.profitod.hu/#gpu)

## A két verzió összehasonlítása

A [natív Windows-próbákban](https://github.com/Profitod7/diktalo-releases/actions/runs/49275223528) ugyanazon a tesztgépen egymás után futott a 0.1.9-es és a 0.1.10-es telepítő. Az idő hat rövid, magyar eSpeak NG-mondat processzoros átírásának mediánja, Automatikus módban. A bemelegítés és a célmezőbe írás kimaradt.

| Windows | 0.1.9 | 0.1.10 | Időcsökkenés | Szóhibák 25 szóból | Egyező mondatok |
| --- | ---: | ---: | ---: | ---: | ---: |
| ARM64 | 8,24 s | 4,15 s | 50% | 12 → 7 | 3/6 → 3/6 |
| x64 | 20,17 s | 12,24 s | 39% | 12 → 7 | 3/6 → 3/6 |

A 6,42 másodperces külön hangpróbán az Automatikus mód ARM64-en 4,25 helyett 3,09 másodpercet, x64-en 10,84 helyett 10,06 másodpercet vett igénybe. Ennél a próbánál csak egy kulcsszót ellenőriztünk. A hat rövid mintán az új változat leglassabb átírása 5,66 és 16,45 másodperc volt. Egyes mondatoknál az újraellenőrzés több időt igényelt, például a hatodik mintánál mindkét gépen.

A kihagyott, betoldott és tévesen felismert szavakat számoltuk össze. Az írásjelek és a kis- és nagybetűk eltérése nem számít. A rövid mintákat a fejlesztés során is használtuk. A valós mikrofonos beszéd, a zaj, a gép terhelése és a grafikus illesztőprogram más eredményt adhat. A tesztgépeken nem mértünk igazolt GPU-gyorsulást. A hat rövid hang egyike sem készült el egy másodpercen belül.

## Első diktálás

Válaszd a **Próbadiktálás** lehetőséget, majd a **Leállítás** gombot. Kapcsold be a diktálást más alkalmazásokban. Kattints a Jegyzettömb üres lapjára, tartsd nyomva a bal vagy jobb Ctrl gombot, majd a kék sáv után beszélj. Engedd fel a gombot, és várd meg az átírást ablakváltás nélkül. Küldés előtt külön ellenőrizd a tagadásokat, a neveket és a számokat.

A [Windows-útmutató](https://diktalo.profitod.hu/Telepites-Windows.txt) a telepített program mellett is megtalálható. A [Mac-kiadás](https://github.com/Profitod7/diktalo-releases/releases/tag/v0.1.9) változatlanul 0.1.9.

## Választható automatikus letöltés

A 0.1.7-es kiadástól a Mac menüsorában vagy a Windows főablakában engedélyezheted a napi verzióellenőrzést és az új telepítő letöltését. Alapból ki van kapcsolva. A telepítést a Letöltések mappából te indíthatod el. A felismerés továbbra is offline fut.

A Mac-alkalmazás tesztaláírással, Apple-hitelesítés nélkül készült. A Windows-próbaverziók kiadói aláírás nélkül érhetők el. A frissítési jegyzék külön aláírása a fájl épségének ellenőrzésére szolgál. Ellenőrizd az eredetet és a [SHA-256 összegeket](https://github.com/Profitod7/diktalo-releases/releases/download/v0.1.10/SHA256SUMS-0.1.10.txt). Ha a rendszer veszélyesnek vagy sérültnek jelzi a fájlt, ne indítsd el, és hagyd bekapcsolva a számítógép védelmét.

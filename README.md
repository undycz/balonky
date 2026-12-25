# Balónkov

Originální webová hra s balónky na kreslené pouti. Tři hry po 30 úrovních v jednom souboru `index.html` bez závislostí: stačí ho otevřít v prohlížeči.

## Hry

- **Výměna**: prohazuješ sousední balónky a spojuješ tři a víc stejných. Cíle se střídají: získat body, prasknout určité barvy, nebo vysvobodit balónky z pavučin. Na úroveň je 20 tahů. Od 2. úrovně přilézá pavouk a zamotává balónky.
- **Šňůra**: vítr fouká šňůru balónků k ježkovi Bodlákovi a ty do ní z foukačky střílíš. Střídá se pět tratí. Od 2. úrovně přilétá vosa a přebarvuje, od 3. úrovně jsou ve šňůře bonusy: led, vichr, petarda a duhová střela.
- **Shluky**: praskáš skupiny stejných balónků a zbytek vyletí vzhůru. Dvakrát za úroveň můžeš vrátit tah. Od 2. úrovně sedají na balónky pavouci a blokují je.

## Speciální balónky

| Balónek | Výměna | Shluky | Co udělá |
| --- | --- | --- | --- |
| Hvězdný | 4 v řadě | – | vyčistí řádek i sloupec |
| Přefouknutý | dvě zkřížené řady | skupina 7+ | praskne se vším okolo |
| Duhový | 5 v řadě | skupina 11+ | vezme celou jednu barvu |

Ve Výměně jdou dva speciální balónky prohodit i mezi sebou.

## Hvězdičky a pouť

Za úroveň dostaneš jednu až tři hvězdičky. Sčítají se ze všech tří her a na pouti za ně přibývají atrakce: kolotoč (6), vláček (15), hrad (30), vzducholoď (50), duha a noční ohňostroj (75) a zlatá socha Bodláka (110). Postup se ukládá v prohlížeči.

## Ovládání

Myš, dotyk nebo klávesnice:

| | Výměna | Šňůra | Shluky |
| --- | --- | --- | --- |
| Šipky | výběr | vlevo a vpravo míří | výběr |
| Mezerník | vzít balónek, šipka ho prohodí | výměna barvy | prasknout |
| Další | | Enter střílí, P je pauza | Z vrátí krok |

Ve Šňůře vyměníš barvu také pravým tlačítkem nebo klepnutím na foukačku.

## Původ obsahu

Kód, grafiku (kreslenou přes canvas), zvuky i hudbu (syntetizované přes Web Audio) generuje sama hra. Nejsou v ní žádné převzaté obrázky, nahrávky ani postavy. Písmo Baloo 2 se načítá z Google Fonts a je pod licencí SIL Open Font License.

## Spuštění online

Hru můžeš zveřejnit přes GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root.


## WBS graf

WBS ili Work Breakdown Structure stablo koristimo kako bismo veće poslove podjelili na manje(takozvane zadatke). 
Tako će primejrice plavi čvorovi prikazivati najsloženiju razinu, dok će se ispod njih granati poslovi manjih razina. 
Listovi stabla će predstavljati zadatke.

![PI](https://github.com/mhajnic1/PI_Projekt/assets/44996650/5a88375d-c9f4-4c9a-9f71-399de599761d)

<br><br>


Budući da se glavna slika WBS stabla ne vidi baš lijepo, graf smo podjelili na tri dijela.

### Lijeva strana 
Grafika i modeli
<br>
![LijevoWBS](https://github.com/mhajnic1/PI_Projekt/assets/44996650/67c18df3-0070-43ea-bac1-a4f1770a8445)
### Sredina
Audio
<br>
<br>
![Sredina](https://github.com/mhajnic1/PI_Projekt/assets/44996650/0cf344c4-dc61-4cba-80cc-66097da37428)
<br>

### Desna strana
Ostatak Audio grane te AI element protivnika
<br>
![DesnoWBS](https://github.com/mhajnic1/PI_Projekt/assets/44996650/76ab2a62-fe70-446f-b9d3-57fbb88094c0)
<br> <br> <br>


# PERT graf
PERT graf jest graf koji prikazuje međusobne ovisnosti i trajanje svih zadataka u poslu.
Svaki zadatak ima svoje trajanje i svoje preduvjete. U koliko svi preduvijeti jednoga zadatka nisu ispunjeni taj se zadatak ne može početi izvršavati.

### Prikaz PERT grafa
**Plavom bojom prikazan je kritičan put.**<br>
![Blank diagram](https://github.com/mhajnic1/PI_Projekt/assets/44996650/5b10b0bc-a32f-4506-bd8b-66150deb2179)


### Tablica zadataka sa trajanjem i preduvjetima

<br>

| IME | OPIS | TRAJANJE | PREDUVJETI |
|:---:|:----------------------------------------------:|:------:|:---------------:|
| 1 | Prva površina i igrač | 3 | / |
| 2 | Kretanje i kamera | 4 | 1 |
| 3| Dodavanje prepreka | 4 | 1 |
| 4 | Dodavanje neprijatelja | 4 | 1,17 |
| 5 | Glavni izbornik | 3 | 1 |
| 6 | Opcija spremanja napretka | 6 | 5 |
| 7 | Combat screen | 3 | / |
| 8 | Animacije za combat screen | 6 | 7 |
| 9 | Pozadinska muzika(freeroam te main menu) | 2 | 5 |
| 10 | Proširenje svijeta | 4 | 1|
| 11 | NPC u freeroamu | 3 | 10 |
| 12 | Funkcionalnosti NPC-a | 5 | 11 |
| 13 | Dodavanje grafičkih elemenata | 5 | 17 |
| 14 | Izgled igrača | 2 | 17 |
| 15 | Zvučni efekti za combat screen | 2 | 7 |
| 16 | Animacije igrice za freeroam | 3 | 2,14 |
| 17 | Izrada storyline-a | 3 | / |
| 18 | Razrada modela za strojno učenje | 9 | / |
| 19 | Dodavanje dizajnerskih detalja | 7 | 8,18 |

Kada smo ovako postavili zadatke, možemo vidjeti za koje zadatke će nam biti potrebno najviše vremena, te zatim ovisno o njima prilagoditi ostale zadatke. Cilj je da svi zadaci koji utječu na kritičan put ne smiju kasniti, jer to direktno znači kašnjenje cijelog projekta.
<br>
Ovdje u tablici točno je prikazano koji zadaci nam ne utječu na kritični put i sa kojima se ne mora započeti istoga trenutka.<br>

IME | POČETNO APSOLUTNO VRIJEME | NAJKASNIJE POČETNO VRIJEME | ZAVRŠNO APSOLUTNO VRIJEME | NAJKASNIJE ZAVRŠNO VRIJEME | KRITIČNI PUT
--- | --- | --- | --- | --- | ---
1 | 0 | 0 | 3 | 3 | *
2 | 3 | 13 | 7 | 17 | 
3 | 3 | 16 | 7 | 20 | 
4 | 3 | 3 | 7 | 7 | *
5 | 3 | 11 | 6 | 14 | 
6 | 6 | 14 | 12 | 20 |
7 | 0 | 4 | 3 | 7 | 
8 | 7 | 7 | 13 | 13 | *
9 | 6 | 18 | 8 | 20 | 
10 | 3 | 8 | 7 | 12 | 
11 | 7 | 12 | 10 | 15 | 
12 | 10 | 15 | 15 | 20 | 
13 | 2 | 15 | 7 | 20 | 
14 | 2 | 5 | 4 | 7 | 
15 | 3 | 18 | 5 | 20 |
16 | 7 | 17 | 10 | 20 | 
17 | 0 | 3 | 2 | 5 | 
18 | 0 | 4 | 9 | 13 | 
19 | 13 | 13 | 20 | 20 | *

<br>
Na kritičnom putu su čvorovi 1, 4, 8 i 19 te kod njih ne smije biti kašnjenja.


### Registracija
- **Namen implementacije:** Omogočiti varen dostop do sistema, ustvarjanje osebnega računa, s katerim lahko uporabljajo dodatne funkcionalnosti (všečkanje, komentarji, personalizacija…).

- **Način implementacije:**
Obrazec v Register.js pošlje podatke na POST /api/users/register. Backend preveri e-pošto, shrani uporabnika v **MongoDB** in vrne **JWT token** v Authorization headerju. Token se uporablja za nadaljnje zahtevke.

- **Način uporabe:**
Uporabnik klikne na sidemenu opcijo “Register”, vnese svoje podatke in klikne “Register”. Po registraciji te aplikacija samodejno preusmeri na stran za prijavo.



### Prijava
- **Namen implementacije:** Omogočiti obstoječim uporabnikom varen dostop do sistema z uporabo e-pošte in gesla, ter omogočiti uporabo funkcionalnosti, ki zahtevajo prijavo.

- **Način implementacije:**
Obrazec v Login.js pošlje podatke na POST /api/users/login. Backend preveri prijavo, vrne **JWT token**, ki ga frontend shrani in pošilja v **Authorization headerju** pri zaščitenih API-jih.

- **Način uporabe:**
Uporabnik klikne na možnost “Login” v navigaciji, vnese e-poštni naslov in geslo ter klikne “Login”.
Po uspešni prijavi je preusmerjen na glavno stran ali osebni profil. Uporabniški token ostane shranjen za trajanje seje.


### Vščkanje novic
- **Namen implementacije:** Omogočiti uporabnikom izražanje mnenja o posamezni novici z všečkom ali ne-všečkom, ter s tem izboljšati interakcijo in zbrati podatke za personalizacijo vsebin in statistiko.

- **Način implementacije:**
Gumba 👍 in 👎 sta del komponente NewsDetail.js.
Klik pošlje POST /api/likes/:newsId z vrednostjo in JWT tokenom v Authorization headerju. Backend preveri avtorizacijo, shrani ali posodobi glas v zbirki likes in vrne novo stanje. Frontend takoj osveži prikaz.

- **Način uporabe:**
Prijavljen uporabnik klikne 👍 ali 👎 pod novico. Sistem shrani glas in osveži števec. Neprijavljeni uporabniki nimajo dostopa do te funkcije.



### Komentiranje novic
- **Namen implementacije:** Omogočiti uporabnikom izražanje mnenja o posamezni novici ter spodbujanje interakcije med uporabniki.

- **Način implementacije:**
Obrazec za komentar je del komponente NewsDetail.js. Ob oddaji se pošlje zahtevek na **POST /api/comments/news/:newsId** skupaj z vsebino komentarja in JWT tokenom v Authorization headerju. Backend shrani komentar v MongoDB s pripadajočim uporabnikom in novico. Komentarji se nato pridobijo z **GET /api/comments/news/:newsId**

- **Način uporabe:**
Prijavljen uporabnik vnese komentar pod novico in klikne **“Pošlji”**. Komentar se prikaže takoj pod obstoječimi komentarji.


### Zeznamki
- **Namen implementacije:** Uporabnikom omogočiti shranjevanje priljubljenih novic za kasnejši ogled.

- **Način implementacije:**
Gumb za zaznamek se nahaja v komponenti NewsItem.js in pošlje zahtevek na **POST /api/bookmarks/:newsId** z JWT tokenom. Backend shrani povezavo med uporabnikom in novico v zbirko bookmarks.
Frontend prikazuje zaznamovane novice prek GET /api/bookmarks in dodatno shranjuje te novice v **AsyncStorage**, da so dostopne tudi brez povezave.

- **Način uporabe:**
Prijavljen uporabnik klikne ikono zaznamka pri novici. Novico si kasneje lahko ogleda v zavihku **»Priljubljene«**.



### Pretvorba besedila v govor (Text-to-Speech)
- **Namen implementacije:** Omogočiti uporabnikom poslušanje vsebine novice namesto branja – koristno za slabovidne, multitasking ali udobnejšo porabo vsebin.

- **Način implementacije:**
Funkcionalnost je implementirana v komponenti NewsDetail.js z uporabo Web Speech API. Ob kliku na gumb  aplikacija sproži **speechSynthesis.speak()** s tekstom novice.
Ob še enom kliku na gumb se predvajanje prekine z **speechSynthesis.cancel()**.

- **Način uporabe:**
Uporabnik odpre podrobnosti novice in klikne na gumb za poslušanje. Besedilo se prebere naglas. Predvajanje lahko kadarkoli prekine.



### Priporočene novice
- **Namen implementacije:** Uporabnikom prikazati vsebine, ki temeljijo na njihovih interesih, ogledih in interakcijah – z namenom večje relevantnosti in boljše uporabniške izkušnje.

- **Način implementacije:**
Po kliku na novico, backend poleg podrobnosti novice vrne še seznam priporočenih člankov prek GET zahtevka. Algoritem temelji na preteklih ogledih, **kategorijah, ključnih besedah in interakcijah uporabnika**.
Komponenta NewsDetail.js prikaže priporočene novice pod aktivno novico, če je uporabnik prijavljen.

- **Način uporabe:**
Prijavljen uporabnik klikne na poljubno novico in pod njenim vsebinskim opisom se prikaže razdelek **»Novice za tebe«** s priporočili, ki jih lahko odpre z enim klikom.








### Registracija
- **Namen implementacije:** Omogočiti varen dostop do sistema, ustvarjanje osebnega računa, s katerim lahko uporabljajo dodatne funkcionalnosti (všečkanje, komentarji, personalizacija…).

- **Način implementacije:**
Na frontend strani smo implementirali obrazec v React komponenti Register.js, ki prek fetch() pošlje podatke na backend na naslov POST /api/users/register.
Backend preveri, ali e-pošta že obstaja, zgošči geslo z **bcrypt** in shrani uporabnika v **MongoDB**.
Po uspešni registraciji backend ustvari **JWT token**, ki se uporabniku pošlje kot **Authorization header**.
Frontend nato ob vsaki naslednji zahtevi vključuje ta token za preverjanje pristnosti (npr. pri GET /api/users/profile).

- **Način uporabe:**
Uporabnik klikne na sidemenu opcijo “Register”, vnese svoje podatke in klikne “Register”. Po registraciji te aplikacija samodejno preusmeri na stran za prijavo.



### Prijava
- **Namen implementacije:** Omogočiti obstoječim uporabnikom varen dostop do sistema z uporabo e-pošte in gesla, ter omogočiti uporabo funkcionalnosti, ki zahtevajo prijavo.

- **Način implementacije:**
Na frontend strani smo implementirali obrazec za prijavo v React komponenti Login.js, ki prek fetch() pošlje podatke (e-pošto in geslo) na backend na naslov POST /api/users/login.
Backend preveri pravilnost e-pošte in gesla (prek **bcrypt.compare**). Če so podatki veljavni, se generira **JWT token**, ki se uporabniku vrne v Authorization headerju.
Frontend shrani token in ga dodaja v Authorization header pri vsakem prihodnjem zahtevku do zaščitenih API-jev (npr. GET /api/users/profile, POST /api/comments, ipd.).

- **Način uporabe:**
Uporabnik klikne na možnost “Login” v navigaciji, vnese e-poštni naslov in geslo ter klikne “Login”.
Po uspešni prijavi je preusmerjen na glavno stran ali osebni profil. Uporabniški token ostane shranjen za trajanje seje.




### Vščkanje novic
- **Namen implementacije:** Omogočiti uporabnikom izražanje mnenja o posamezni novici z všečkom ali ne-všečkom, ter s tem izboljšati interakcijo in zbrati podatke za personalizacijo vsebin in statistiko.

- **Način implementacije:**
V frontend aplikaciji se pri vsaki novici prikažeta ikoni za všečkaj in ne-všečkaj, implementirani znotraj komponente NewsDetail.js.
Ob kliku uporabnik pošlje zahtevek na POST /api/likes/:newsId z označeno vrednostjo (like: true ali false) in JWT tokenom v Authorization headerju.
Backend preveri JWT (prek middleware), nato v zbirki likes poišče ali obstaja zapis za danega uporabnika in novico:

če obstaja, ga posodobi;

če ne obstaja, ga ustvari.
Backend vrne posodobljeno število glasov.
Frontend na podlagi odziva osveži števec in stanje gumba (npr. obarvana ikona, če je že glasoval).

- **Način uporabe:**
Uporabnik klikne na možnost “Login” v navigaciji, vnese e-poštni naslov in geslo ter klikne “Login”.
Po uspešni prijavi je preusmerjen na glavno stran ali osebni profil. Uporabniški token ostane shranjen za trajanje seje.




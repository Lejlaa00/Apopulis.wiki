# Registracija uporabnika
Naziv funkcionalnosti: Registracija (User Registration)

Namen implementacije:
Uporabnikom omogočiti ustvarjanje osebnega računa, s katerim lahko uporabljajo dodatne funkcionalnosti (všečkanje, komentarji, personalizacija…).

Način implementacije:
Na frontend strani smo implementirali obrazec v React komponenti RegisterForm.jsx, ki prek fetch() pošlje podatke na backend (POST /users/register). Backend preveri e-pošto, zgošči geslo z bcrypt in shrani uporabnika v MongoDB. Če je uspešno, se uporabnik avtomatsko prijavi (seja).

Način uporabe:
Uporabnik klikne na “Registracija”, vnese podatke, klikne “Potrdi” in se preusmeri na glavno stran z novicami.
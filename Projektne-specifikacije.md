# Projektne specifikacije
## 1.1 Namen dokumenta
Ta dokument opredeljuje programske zahteve za mobilno in spletno aplikacijo za agregacijo novic. Aplikacija uporabnikom omogoča pregled aktualnih novic, razvrščenih po različnih kriterijih, ter prikazuje statistične podatke povezane z interakcijami uporabnikov ( število komentarjev, všečkov).

Cilj dokumenta je zagotoviti jasne tehnične smernice za razvoj in testiranje aplikacije.

## 1.2 Ciljna publika
- Člani ekipe
- Mentorji in ocenjevalci projekta
- Potencialni bodoči razvijalci


## 1.3 Obseg sistema
Projekt vključuje razvoj spletne in desktop aplikacije, ki se povezuje z backend strežnikom. 

_Desktop aplikacija omogoča:_
- uvoz in prikazovanje novic iz različnih virov,
- spreminjanje in dodajanje novic,
- razvrščanje po kategorijah po ključnih besedah;

_Web aplikacija omogoča:_
- prikaz po kategorijah, ključnih besedah in popularnosti,
- prikaz statistike o vsebinah in interakcijah,
- interakcije z novicami (všečki, komentarji),
- personalizirano izkušnjo za vsakega uporabnika (personalizirana statistika);


Kratica/Izraz | Pomen
-- | --
UI | Uporabniški vmesnik
API | Application Programming Interface
REST | Representational State Transfer (slog spletnih storitev)
MongoDB | Dokumentno usmerjena baza podatkov
JWT / Seje | Način preverjanja pristnosti uporabnikov
Interakcija | Všeček, komentar, ogled, zaznamek ipd.

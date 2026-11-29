# Heuristička evaluacija (Nielsenovih 10 pravila)

Evaluacija je rađena pregledom koda prozora (prijava, prozor uposlenika, prozor administratora, bočna traka, dijalozi),
poruka i prevoda. Aplikacija nije posmatrana uživo s korisnicima, pa su ocjene procjena stručnjaka, ne rezultat testiranja s ljudima.
Težina: 1 kozmetika, 2 manja, 3 veća, 4 katastrofalna.

| # | Pravilo | Nalaz | Težina | Stanje |
|---|---|---|---|---|
| 1 | Vidljivost stanja sistema | Dok program radi (učitavanje, slanje) dugmad se onemoguće, ali ništa ne pokazuje da se nešto dešava | 3 | Ispravljeno: tanka traka napretka na vrhu oba prozora i na prijavi dok traje rad |
| 1 | Vidljivost stanja sistema | Uspjeh i greška se pokazuju zelenim i crvenim redom, status mjeseca u zaglavlju, mjesečni podsjetnici | - | Zadovoljeno |
| 2 | Povezanost sistema i stvarnog svijeta | Jezik je bosanski (i engleski), nazivi kao u papirnoj šihtarici (šifra, odobravanje, vraćeno na ispravku) | - | Zadovoljeno |
| 2 | Povezanost sistema i stvarnog svijeta | Dugmad "Da/Ne" u pitanjima bila su uvijek bosanska, i u engleskom sučelju | 2 | Ispravljeno: prate jezik |
| 3 | Kontrola i sloboda korisnika | Esc i Enter nisu radili u dijalozima (unos, šifra, osoba, tekst) | 3 | Ispravljeno: Esc odustaje, Enter potvrđuje |
| 3 | Kontrola i sloboda korisnika | Brisanje svih unosa dana nije tražilo potvrdu i nije se moglo poništiti | 3 | Ispravljeno: pita prije brisanja |
| 3 | Kontrola i sloboda korisnika | Greška pri uređivanju praznika: nije bilo načina da se izmjena napusti | 2 | Ispravljeno: dugme "Odustani" pri uređivanju |
| 4 | Dosljednost i standardi | Brisanje je svuda kanta, uređivanje olovka; "Odustani" u dijalozima, "Zatvori" za prozore | - | Zadovoljeno |
| 4 | Dosljednost i standardi | Brisanje praznika javljalo grešku iako uspije; šifre nisu imale brisanje | 3 | Ispravljeno u v0.1.13 |
| 5 | Sprečavanje grešaka | Lozinka se upisuje naslijepo, pri promjeni dva puta | 2 | Ispravljeno: "Prikaži lozinku" na prijavi, pri promjeni i u formi osobe |
| 5 | Sprečavanje grešaka | Predaja, odobravanje, brisanje, reset lozinke traže potvrdu; zadani praznici su zaključani; sistemske šifre se ne brišu | - | Zadovoljeno |
| 6 | Prepoznavanje umjesto pamćenja | Dugmad samo s ikonom imaju opis (tooltip) | - | Zadovoljeno |
| 6 | Prepoznavanje umjesto pamćenja | Značenje boja šifara i statusa nije bilo objašnjeno na jednom mjestu | 2 | Ispravljeno: u pomoći |
| 7 | Fleksibilnost i efikasnost | Nije bilo nijedne tipkovničke prečice | 3 | Ispravljeno: F5 osvježi, Ctrl+N novi unos/osoba/šifra, Alt+lijevo/desno mjesec, F1 pomoć |
| 8 | Estetski i minimalistički dizajn | Pregled administratora imao ponavljanu karticu "Zadnje promjene" (isto kao Revizija) | 2 | Uklonjeno u v0.1.13 |
| 8 | Estetski i minimalistički dizajn | Stavka "Za pažnju" je imala dugme "Otvori" koje ne radi ništa | 2 | Ispravljeno u v0.1.13 |
| 9 | Pomoć pri prepoznavanju i ispravljanju grešaka | Greške su na bosanskom, jasne, s radnjom ("Pokušaj ponovo"); odbijanja servera objašnjena jezikom korisnika | - | Zadovoljeno |
| 9 | Pomoć pri prepoznavanju i ispravljanju grešaka | Pri uvozu CSV-a prozor za biranje datoteke nije pokazivao nijednu datoteku | 3 | Ispravljeno u v0.1.13 |
| 10 | Pomoć i dokumentacija | U programu nije bilo nikakve pomoći | 3 | Ispravljeno: dugme "Pomoć" (F1) u bočnoj traci, prilagođeno ulozi |
| - | Pristupačnost (uz 6 i 7) | Dugmad samo s ikonom nisu imala ime za čitač ekrana | 2 | Ispravljeno: ime je tekst opisa |

## Šta nije urađeno i zašto

- **Poništavanje (undo)** unosa nije pravljeno; zamijenjeno je potvrdom prije brisanja. Pravi undo traži promjenu servera.
- **Provjera u prozoru s korisnicima** nije rađena. Preporuka: 3 do 5 uposlenika i jedan administrator izvedu zadatke
  (upiši mjesec i predaj, ispravi vraćenu šihtaricu, odobri tim, dodaj osobu, resetuj lozinku) uz glasno razmišljanje.
- **Prozor aplikacije** nije posmatran uživo u ovoj sesiji: izgled nove trake napretka i dugmadi "Prikaži lozinku" treba pogledati u labu.
- Brisanje osoba nije dodano (osoba ima šihtarice i revizijske zapise); koristi se deaktivacija.

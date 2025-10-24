## Funkcijski zahtjevi

### Student

⦁	chat s AI-agentom

⦁	chat s stručnjakom/psihologom

⦁	vidjeti povijest razgovora s AI-agentom i stručnjakom/stručnjacima

⦁	na početku interakcije student ispunjava kratku anketu od dva-tri pitanja u kojoj opisuje svoj problem i daje svoje mišljenje o ozbiljnosti problema ocjenom od 1 do 10

⦁	na temelju studentovog inputa AI-agent procjenjuje ozbiljnost situacije i temeljem procjene odlučuje treba li student  stručnu pomoć, u suprotnom će student nastaviti razgovor s AI-agentom

⦁	registracija korisnika, prijava i dojava, uređivanje i brisanje korisničkog računa, resetiranje lozinke putem emaila

⦁	mogućnost povezivanja Google kalendara

⦁	student nakon interakcije s AI-agentom/stručnjakom može ocijeniti zadovoljstvo s razgovorom i komentirati svoje iskustvo, ocjene i komentari isključivo za razvoj i poboljšanje aplikacije i nisu javno dostupni

⦁	studenti su anonimni

⦁	studenti mogu vidjeti korisničke račune stručnjaka/psihologa



### Stručnjak/psiholog

⦁	psiholozi imaju burzu studenata na kojoj vide kratki opis i procjenu AI-agenta studentovog problema i anketu koju je student ispunio, mogu odabrati s kojim studentima će razgovarati

⦁	ako neki student dugo čeka stručnjak mora najprije prihvatiti njegov zahtjev za razgovor, a nakon toga može dalje odabirati

⦁	predložiti termin online-razgovora sa studentom i započeti razgovor sa studentom

⦁	vidjeti termine online-razgovora sa studentima u kalendaru, mogućnost povezivanja Google kalendara


### Admin

⦁	upravljati korisnicima, u slučaju nepridržavanja pravila može suspendirati korisnički račun studentu ili stručnjaku

⦁	pregledavati razgovore i interakcije studenata s AI-agentom i studenata sa stručnjacima





## Nefunkcijski zahtjevi

### Sigurnost

⦁	lozinke moraju biti šifrirane (npr. pomoću bcrypt-a)

⦁	komunikacija između klijenta i poslužitelja koristi HTTPS protokol

⦁	Sustav mora imati mehanizme autentikacije i autorizacije

⦁	Osjetljivi podaci kao što su osobni podaci ne smiju se pohranjivati u otvorenom obliku

⦁	Sustav mora biti otporan na XSS, CSRF i SQL injection napade



### Upotrebljivost

⦁	sučelje mora biti intuitivno i jednostavno za korištenje

⦁	aplikacija mora biti responzivna (prilagođena mobitelima i tabletima)

⦁	dizajn mora biti dosljedan na svim stranicama

⦁	sustav mora odgovarati na korisničke zahtjeve u manje od 6 sekunde

⦁	sustav mora podržavati barem 200 istovremenih korisnika

⦁	vrijeme učitavanja početne stranice ne smije prelaziti 3 sekunde



### Pouzdanost

⦁	sustav mora biti dostupan 99% vremena

⦁	sustav mora imati mehanizme za oporavak od greške



### Kompatibilnost

⦁	aplikacija mora ispravno raditi na modernim preglednicima (Chrome, Firefox, Edge, Safari)


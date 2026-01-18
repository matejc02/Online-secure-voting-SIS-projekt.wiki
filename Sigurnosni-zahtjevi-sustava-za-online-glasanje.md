# Sigurnosni zahtjevi sustava za online glasanje

U ovom poglavlju opisani su osnovni sigurnosni zahtjevi koje mora zadovoljiti sustav za online glasanje kako bi se osigurala pouzdanost, sigurnost i povjerenje korisnika u cijeli proces glasanja.

## Autentifikacija
Autentifikacija je sigurnosni zahtjev koji osigurava da samo ovlaštene osobe mogu sudjelovati u procesu glasanja. Prije nego što glasač može predati svoj glas, sustav mora provjeriti njegov identitet kako bi se spriječilo lažno predstavljanje i višestruko glasanje. U online sustavima glasanja to se najčešće ostvaruje pomoću korisničkih računa, jednokratnih lozinki, digitalnih certifikata ili nacionalnih elektroničkih identiteta. Važno je naglasiti da se autentifikacija koristi isključivo za potvrdu prava glasa, dok se identitet glasača kasnije ne smije povezati s njegovim glasom, kako bi se očuvala privatnost. [1]

## Povjerljivost glasova
Povjerljivost glasova znači da sadržaj glasa mora ostati tajan tijekom cijelog procesa glasanja. Nitko osim samog glasača i ovlaštenog sustava ne smije imati uvid u odabranu opciju. Kako bi se to osiguralo, glasovi se šifriraju odmah nakon slanja te ostaju šifrirani tijekom prijenosa i pohrane. Na taj način sprječava se neovlašteno čitanje glasova, prisluškivanje komunikacije i curenje osjetljivih podataka. Povjerljivost je ključna jer štiti slobodu izbora i smanjuje mogućnost manipulacije ili pritiska na glasače. [2]

## Integritet glasa
Integritet glasa znači da se glas nakon slanja ne smije mijenjati, brisati ili zamijeniti. Sustav mora jamčiti da je svaki glas pohranjen točno onako kako ga je glasač poslao i da će takav biti uključen u konačne rezultate. Ako integritet nije osiguran, postoji rizik manipulacije izbornim rezultatima, što izravno ugrožava povjerenje u sustav. U praksi se integritet osigurava sigurnosnim mehanizmima koji omogućuju otkrivanje i dokazivanje bilo kakvih neovlaštenih izmjena podataka. [3]

## Anonimnost
Anonimnost osigurava da se ne može saznati tko je glasao za koju opciju. Iako sustav u početnom koraku mora provjeriti identitet glasača kako bi potvrdio njegovo pravo glasa, nakon predaje glasa ta se povezanost mora ukloniti. To znači da se glas pohranjuje na način da se više ne može povezati s konkretnom osobom. Time se štiti privatnost glasača i smanjuje mogućnost pritiska, ucjene ili nadzora nad njihovim izborom. Anonimnost je vrlo važna jer omogućuje glasačima da slobodno izraze svoje mišljenje bez straha od negativnih posljedica. [4]

## Verifikacija
Verifikacija omogućuje provjeru ispravnosti procesa glasanja i konačnih rezultata. Sustav treba omogućiti glasaču osjećaj sigurnosti da je njegov glas uspješno zaprimljen i da je uključen u brojanje. Istovremeno, mora postojati mogućnost provjere ukupnih rezultata bez otkrivanja identiteta glasača. Ovaj sigurnosni zahtjev povećava transparentnost cijelog izbornog procesa i povjerenje u sustav online glasanja. Verifikacija je posebno važna kod elektroničkog glasanja jer ne postoji fizička kontrola kao kod klasičnih izbora, pa je potrebno osigurati dodatne mehanizme provjere. [5]

---

## Literatura

[1] D. Temoshok i sur., „NIST SP 800-63B-4: Digital identity guidelines - authentication and authenticator management“, National Institute of Standards and Technology (U.S.), Gaithersburg, MD, NIST SP 800-63B-4, kol. 2025. doi: 10.6028/NIST.SP.800-63B-4.  

[2] „What is encryption?“ Pristupljeno: 16. siječanj 2026. [Na internetu]. Dostupno na: https://www.cloudflare.com/learning/ssl/what-is-encryption/  

[3] „What is Data Integrity? | IBM“. Pristupljeno: 16. siječanj 2026. [Na internetu]. Dostupno na: https://www.ibm.com/think/topics/data-integrity  

[4] „Anonymity“, Electronic Frontier Foundation. Pristupljeno: 16. siječanj 2026. [Na internetu]. Dostupno na: https://www.eff.org/issues/anonymity 
 
[5] „Electronic voting“, Wikipedia. 06. prosinac 2025. Pristupljeno: 16. siječanj 2026. [Na internetu]. Dostupno na: https://en.wikipedia.org/w/index.php?title=Electronic_voting&oldid=1326047990

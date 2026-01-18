# Sigurno online glasanje
## Nastanak online glasanja
Online izbori postali su sastavni i sve važniji dio našeg digitaliziranog svijeta. Zbog sve veće digitalizacije koju svakodnevno vidimo, sve veću potrebu imamo da naše operacije ili poslove olakšamo uz tehnologiju. Nakon pojave e-osobna i drugih naših dokumenata putem pametnih uređaja koje nam dokazuju vjerodostojnost i identitet, potreba za fizičkim odlaskom na lokaciju radi obavljanja administrativnih radnji postaje sve manja. Iz tog razloga ljudi su skloni manje ići na izbore te ih je potrebno potaknuti na glasanje. 

## Problematika glasanja
Kao što smo spomenuli kako je potrebno potaknuti glasače na glasanje da mogu izraziti svoju volju potrebno je pozabaviti se izazovima koji dolaze uz tu problematiku. Za početak imamo tajnost glasa (eng. ballot secrecy) koji ima za cilj da svaki birač izrazi svoju volju. Ovaj pristup će riješiti problem kod npr. otvorenih glasanja gdje se birači boje izraziti svoju volju te im stvara nelagodu. Druga jako bitna stavka je end-to-end povjerljivost. Najveći strah i najveći rizik online glasanja zbog kojeg se mnogi protive prelasku na digitalno glasanju je zlouporaba našeg glasa. Postoji rizik da se naš glas izmijeni ili da glas bude izgubljen prilikom slanja odgovora. Takve promjene ne moraju nastati samo zbog namjerne manipulacije, nego i zbog nepoznatih softverskih grešaka. Međutim, kako bi se osiguralo da konačni rezultat bude prihvaćen samo ako ispravno odražava glasove birača, čak i ako dijelovi sustava glasanja ne rade ispravno, sustav glasanja mora biti end-to-end provjerljiv.

Više od skoro 50 godina istraživači i razvojni inženjeri dizajniraju, implementiraju i analiziraju end-to-end provjerljive sustave online glasanja koji osiguravaju tajnost glasa i druga korisna svojstva. Počevši od rada Josha Benaloha 1980-ih objavljene su stotine znanstvenih radova o ovom izazovu, a implementirani su i brojni sustavi online glasanja koji kriptografijom nastoje kombinirati tajnost glasa i end-to-end provjerljivost.

# Kriptografija
Svi povjerljivi sustavi u domeni online glasanja imaju kriptografske gradivne blokove. Jedan od njih smo spomenuli a to je digitalni potpis koji se koristi kako bi različite strane mogle provjeriti da poruke kao glas dolaze od naznačene osobe. Kod samog postupka je potrebno da se računski korak izvede ispravno, bez otkrivanja dodatnih informacija kao npr. tajni ključ korištenog u izračunu. Taj proces zovemo **dokaz nultog stanja**(eng.zero-knowledge proofs). S tim smo dobili javnu povjerljivost i tajnost podataka. 

Shema kriptografije javnog ključa (PKE) omogućuje svima da šifriraju poruke tako da sadržaj dobivenih šifra može pročitati samo predviđeni primatelj i nitko drugi.

![public-key](https://github.com/user-attachments/assets/9878bdc6-403a-4f41-9243-c568e206c331)

## Literatura

[1] F. Moser, J. Müller, V. Cortier, A. Debant, P. Gaudry, A. Goetschmann, R. Küsters, and M. Volkamer, *A Study of Mechanisms for End-to-End Verifiable Online Voting*. Bonn, Germany: Bundesamt für Sicherheit in der Informationstechnik (BSI), 2024. Version 2024-01, 26 Aug. 2024. [Online]. Available: https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/Studies/Cryptography/End-to-End-Verifiable_Online-Voting.pdf?__blob=publicationFile&v=4


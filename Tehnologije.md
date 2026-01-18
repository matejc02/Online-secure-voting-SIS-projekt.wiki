# Tehnologije korištene u projektu

Sigurnosni zahtjevi sustava (autentifikacija/autorizacija, integritet, povjerljivost, anonimnost i provjerljivost procesa) ostvaruju se kombinacijom više tehnologija i kriptografskih gradivnih blokova: JWT, secrets, Zero-Knowledge Proof (ZKP), blockchain, RSA, SHA-256 i digitalni potpis.



---

## JWT (JSON Web Token)

JWT (JSON Web Token) je standard za prijenos informacija između klijenta i poslužitelja u obliku tokena, često korišten za autentifikaciju i autorizaciju API poziva.  
Token se sastoji od tri dijela:
- **Header** – meta-informacije o tokenu (npr. algoritam potpisa)
- **Payload** – podaci/claimovi (npr. identitet i uloga korisnika)
- **Signature** – kriptografski potpis koji omogućuje provjeru da token nije mijenjan

Tipičan tijek:
1. Korisnik se prijavi (login).
2. Sustav izdaje JWT.
3. Klijent šalje JWT uz svaki sljedeći zahtjev prema zaštićenim endpointima.
4. Backend provjerava potpis i claimove te odlučuje dopušta li pristup resursu.

---

## Secrets (kriptografske tajne)

“Secrets” su osjetljivi podaci koji se moraju čuvati i kontrolirano koristiti unutar sustava, npr.:
- enkripcijski ključevi
- lozinke i njihove hash vrijednosti
- API ključevi
- nasumične vrijednosti/tokeni visoke entropije

U sustavima glasanja “secrets” su bitni jer kompromitacija tajnih vrijednosti često vodi do kompromitacije autentifikacije, integriteta ili privatnosti.

---

## Zero-Knowledge Proof (ZKP)

Zero-Knowledge Proof (dokaz nultog znanja) je kriptografski pristup u kojem jedna strana može dokazati da je tvrdnja istinita bez otkrivanja dodatnih informacija (osim same istinitosti tvrdnje).

U kontekstu online glasanja, ZKP se koristi kako bi se omogućilo:
- provjeriti da je glas valjan (npr. odabir je u dozvoljenom skupu)
- provjeriti da su kriptografske transformacije napravljene ispravno
- zadržati privatnost (ne otkriti za koga se glasalo, niti tko je glasao)

Primjeri protokola/obitelji (za budući rad): zk-SNARKs, zk-STARKs, Bulletproofs.

---

## Blockchain

Blockchain je digitalni registar zapisa organiziran u blokove povezane kriptografskim hash-ovima.  
Ključna ideja je da izmjena starijih zapisa postaje teško izvediva bez ostavljanja traga, jer se narušava lanac hash poveznica.

U kontekstu glasanja, blockchain (ili općenito “append-only” log) se često koristi za:
- transparentnost (objava zapisa relevantnih za audit)
- integritet (detekcija neovlaštenih izmjena)
- lakšu neovisnu verifikaciju (auditor može provjeriti konzistentnost lanca)

> Napomena: Blockchain sam po sebi ne rješava privatnost—privatnost se tipično postiže enkripcijom, mixnetovima, homomorfnim zbrajanjem i/ili ZKP dokazima.

---

## RSA (asimetrična kriptografija)

RSA (Rivest–Shamir–Adleman) je asimetrični kriptografski algoritam koji koristi par ključeva:
- **Javni ključ (public key)** – dijeli se javno
- **Privatni ključ (private key)** – ostaje tajan

RSA se može koristiti za:
- enkripciju (javni ključ šifrira, privatni dešifrira)
- digitalni potpis (privatni ključ potpisuje, javni provjerava)

U sustavu glasanja RSA je koristan jer omogućuje autentikaciju poruka i zaštitu integriteta bez dijeljenja privatnog ključa.

---

## SHA-256 (hash funkcija)

SHA-256 je kriptografska hash funkcija iz SHA-2 obitelji koja daje sažetak duljine **256 bita**.

Tipične primjene u web i sigurnosnim sustavima:
- hashiranje lozinki (spremanje hash-a umjesto lozinke)
- provjera integriteta (svaka promjena ulaza mijenja hash)
- izgradnja identifikatora zapisa (npr. hash bloka)

---

## Digitalni potpis

Digitalni potpis služi za:
- **autentičnost** (tko je poslao poruku)
- **integritet** (poruka nije mijenjana)

Osnovni princip:
1. Pošiljatelj potpisuje poruku privatnim ključem.
2. Primatelj provjerava potpis javnim ključem.

U e-glasanju, potpisi su ključni jer omogućuju provjeru da je glasački zapis (ili neki njegov kriptografski “omot”) nastao od ovlaštene strane i da nije naknadno izmijenjen.

---

## Literatura 

[1]	Auth0, „JSON Web Token Introduction - jwt.io“, JSON Web Tokens - jwt.io. Pristupljeno: 15. siječanj 2026. [Na internetu]. Dostupno na: https://jwt.io/introduction

[2]	„Zero-knowledge proofs explained in 3 examples“. Pristupljeno: 15. siječanj 2026. [Na internetu]. Dostupno na: https://www.circularise.com/blogs/zero-knowledge-proofs-explained-in-3-examples

[3]	„What Is Blockchain? | IBM“. Pristupljeno: 15. siječanj 2026. [Na internetu]. Dostupno na: https://www.ibm.com/think/topics/blockchain

[4]	„RSA cryptosystem“, Wikipedia. 01. siječanj 2026. Pristupljeno: 15. siječanj 2026. [Na internetu]. Dostupno na: https://en.wikipedia.org/w/index.php?title=RSA_cryptosystem&oldid=1330534249

[5]	„What is SHA- 256? | Encryption Consulting“. Pristupljeno: 15. siječanj 2026. [Na internetu]. Dostupno na: https://www.encryptionconsulting.com/education-center/sha-256/






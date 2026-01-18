# Sigurnosno testiranje (XSS i SQL Injection)

okus testiranja bio je na dvjema ranjivostima koje spadaju među najpoznatije i najopasnije klase napada u web aplikacijama: Cross-Site Scripting (XSS) i SQL Injection (SQLi). [1][2]

## Cilj testiranja

Cilj testiranja bio je:
- Provjeriti može li se kroz korisnički unos izvršiti zlonamjerni JavaScript u pregledniku korisnika (XSS). [1]
- Provjeriti može li se manipulirati SQL upitima (npr. autentifikacija, dohvat podataka) ubacivanjem SQL sintakse u ulazne parametre (SQL Injection). [2]
- Dokumentirati uočene slabosti i navesti preporuke za mitigaciju (sanitizacija/encoding outputa, parametarski upiti, validacija inputa). [1][2]
## XSS (Cross-Site Scripting)

### Opis napada
XSS je ranjivost u kojoj napadač uspije ubaciti zlonamjerni JavaScript (ili HTML) u sadržaj koji aplikacija vraća korisniku, pa se taj kod izvrši u pregledniku žrtve. To može dovesti do krađe sesije, manipulacije prikazom stranice ili slanja zahtjeva u ime korisnika. [1]

SS ranjivosti bile su osobito popularne i česte u vrijeme kada se u frontend aplikacijama masovno koristio klasični stari JavaScript bez današnjih okvira(eng. framework), primjerice `innerHTML` za dinamičko ubacivanje korisničkog sadržaja u DOM.

### Zašto je `innerHTML` bio problem

`innerHTML` direktno interpretira zadani string kao HTML kod. Ako se u njega ubaci korisnički unos bez prethodne sanitizacije ili escapinga, preglednik će:

- parsirati HTML
- izvršiti JavaScript kod
- omogućiti napadaču izvršavanje proizvoljnog skripta u kontekstu aplikacije

Primjer ranjivog koda:

```javascript
element.innerHTML = userInput;
Najčešći oblici XSS-a su:
- Reflected XSS (odraz): payload dolazi iz requesta i odmah se “reflektira” u response. [1]
- Stored XSS (pohranjeni): payload se pohranjuje (npr. u bazu) i kasnije se prikazuje drugim korisnicima. [1]

##SQL Injection (SQLi)

SQL Injection je ranjivost u kojoj napadač ubaci SQL sintaksu u ulaz (query parametre, form data, JSON) kako bi promijenio značenje SQL upita koji aplikacija izvršava. Time je moguće, ovisno o ranjivosti, zaobići autentifikaciju, čitati osjetljive podatke ili mijenjati/brisati podatke.
### Primjer payloada

```html
<script>alert('XSS')</script>
```

Ako se u pregledniku izvrši JavaScript (npr. `alert`), to upućuje na ranjivost (nedostatan output encoding ili prikaz **raw HTML-a**).

### Preporuke (mitigacija)

OWASP naglašava važnost **kontekstnog output encodinga**, ovisno o tome prikazuje li se vrijednost u:

- HTML tijelu  
- HTML atributu  
- URL-u  
- JavaScript kontekstu  

---

## SQL Injection (SQLi)

### Opis napada

SQL Injection je ranjivost u kojoj napadač ubaci SQL sintaksu u ulaz (query parametre, form data, JSON) kako bi promijenio značenje SQL upita koji aplikacija izvršava.

Ovisno o ranjivosti, moguće je:
- zaobići autentifikaciju
- čitati osjetljive podatke
- mijenjati ili brisati podatke

---

### Kako je testirano (primjer)

Testiranje SQLi provedeno je ubacivanjem tipičnih SQL payloadova u inpute koji potencijalno utječu na SQL upite, npr.:
- login forma
- pretraga
- filtriranje
- dohvat po ID-u

---

### Primjer payloada (čest test za bypass logike)

```text
tom' or '1'='1
```

OWASP navodi da kod **parametriziranih upita** (prepared statements / parameterized queries) ovakav unos ne bi trebao promijeniti namjeru upita, nego se tretira kao običan string.

---

### Primjer ranjivog i sigurnog upita (konceptualno)

**Ranjivo (string concatenation):**

```sql
SELECT * FROM users 
WHERE username = '<INPUT>' 
AND password = '<INPUT>';
```

**Sigurno (parametrizacija):**

```sql
SELECT * FROM users 
WHERE username = ? 
AND password = ?;
```

Ključna razlika je u tome što parametrizacija odvaja **kod (SQL upit)** od **podataka (korisnički unos)** i time sprječava promjenu logike upita.

---

### Preporuke (mitigacija)

OWASP kao primarne obrane navodi:
- Prepared statements (parametrizirani upiti)
- (Dodatno) allow-list validaciju inputa
- Escaping korisničkih unosa **nije preporučen** kao primarna obrana

---

## Rezultati testiranja (popuniti prema projektu)

### XSS

- **Testirano na:** `<navedi stranicu / endpoint / polje>`
- **Payload:** `<navedi payload koji si koristio>`
- **Rezultat:** `<nije ranjivo / ranjivo / djelomično>`
- **Objašnjenje:**  
  `<nije prošlo zbog sanitizacija>`

---

### SQL Injection

- **Testirano na:** `<navedi endpoint (npr. /login, /candidates?id=...)>`
- **Payload:** `<navedi payload koji si koristio>`
- **Rezultat:** `<nije ranjivo / ranjivo / djelomično>`
- **Objašnjenje:**  
  `U samom Python okruženju nije korišten sirovi sql kod nego se koristi unutar drugih funkcija pomoću kojeg je napadaču puno teže jer upisom same sql naredbe skripta neće reagirati.`

---

## Literatura

- OWASP Cheat Sheet Series, **Cross Site Scripting Prevention Cheat Sheet**  
  https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html

- OWASP Cheat Sheet Series, **SQL Injection Prevention Cheat Sheet**  
  https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html

- Pallets, **Security Considerations — Flask Documentation**  
  https://flask.palletsprojects.com/en/stable/web-security/

- OWASP Cheat Sheet Series, **Injection Prevention Cheat Sheet**  
  https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet.html
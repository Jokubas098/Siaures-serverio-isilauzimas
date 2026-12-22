# 💻 Serverio įsilaužimas

Viktorina visai klasei kibernetinio įsilaužimo stiliumi. Nemokamas demonstracinis klausimų rinkinys veikia be paskyros, o mokytojai su pilna prieiga kuria savo rinkinius.

**Žaisti:** https://jokubas098.github.io/Siaures-serverio-isilauzimas/

1. Mokytojas spaudžia **„Sukurti žaidimą“** ir projektoriuje parodo 5 skaitmenų kodą.
2. Mokiniai atsidaro tą patį adresą, spaudžia **„Prisijungti“** ir įveda kodą, vardą, avatarą bei slaptažodį.
3. Atsakai teisingai → atidarai serverio dėžę → renki ₿ KriptoCoin arba įsilauži į draugą, atspėjęs jo slaptažodį.

⚠ Mokytojo langas yra žaidimo serveris: neuždarykite jo, kol vyksta žaidimas.

## 👩‍🏫 Mokytojų paskyros (Firebase)

Mokytojai prisijungia su Google arba el. paštu ir gali kurti savo klausimų rinkinius (taip pat įklijuoti iš Excel), juos bendrinti su kolegomis ir žaisti su klase.

- Nustatymai: `index.html` faile `FIREBASE_CONFIG`.
- Saugumo taisyklės: `firestore.rules` (įklijuokite Firebase → Firestore → Rules).
- Mokytojų sąrašas – kolekcija `mokytojai` (dokumento ID = el. paštas mažosiomis raidėmis, laukas `admin: true` administratoriui, laukas `iki` – prieigos pabaigos laikas; be jo prieiga neterminuota).
- Kol `FIREBASE_CONFIG` neįrašytas, žaidimas veikia be prisijungimo su įmontuotais Kalėdų klausimais.

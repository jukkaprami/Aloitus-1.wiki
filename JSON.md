# Javascript object notation
JSON on menetelmä objektien ominaisuuksien tallentamiseen avain-arvo-pareina. JSON-objektit ovat tekstimuodossa (merkkijonoja) ja ne voidaan tallentaa suoraan tekstitiedostoon joko yksittäisinä objekteina tai muodostuvana listana. JSON-tuki on Pythonin sisäänrakennettu kirjasto.

```python

# Määritellään Python-sanakirja
jumppari = {'nimi': 'Erkki', 'Pituus': 171, 'Paino': 75.5}

json_jumppari = json.dumps(jumppari)

print(json_jumppari)
```

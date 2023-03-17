# Javascript object notation
JSON on menetelmä objektien ominaisuuksien tallentamiseen avain-arvo-pareina. JSON-objektit ovat tekstimuodossa (merkkijonoja) ja ne voidaan tallentaa suoraan tekstitiedostoon joko yksittäisinä objekteina tai muodostuvana listana. JSON-tuki on Pythonin sisäänrakennettu kirjasto.

```python

# Määritellään Python-sanakirja
jumppari = {'nimi': 'Erkki', 'Pituus': 171, 'Paino': 75.5}
jumppari2 = {'nimi': 'Essi', 'Pituus': 165, 'Paino': 61.2}

json_jumppari = json.dumps(jumppari)

print(json_jumppari)
```

JSON-muotoon muuttaminen on perusteltua silloin, kun tiedot halutaan tallentaa tiedostoon. Tiedostoksi tallennettaessa käytetään
metodia json.dump(data, file), jossa toisena parametrina on tiedosto, johon JSON-objekti(data) halutaan tallentaa. Tiedosto on valmisteltava
ennen tallennusta kirjoittamista varten. Kirjoittamisen jälkeen tiedosto on muistettava sulkea, jotta sitä voidaan myöhemmin lukea uudelleen.
Seuraavassa taulukossa on tiedoston käsittelyyn liittyvät tärkeimmät komennot:

|Komento tai parametri|Tarjoitus|
| ----| -----|
|open(file, mode) | Avaa nimetyn tiedoston (file) haluttuun tilaan (mode) |
|file.close() | Sulkee tiedoston (file) |
|"," | Lukutila: tiedostoa voi vain lukea, mutta ei muokata |
|"w" | Kirjoitusmoodi: tiedosto ylikirjoitetaan, vanhat tiedot häviävät |
|"a" | Lisäystila (append): tallennus tapahtuu tiedoston loppuun, vanhat tiedot häviävät |
|"x" | Luontitila(create): luo uuden tiedoston, antaa virheen, jos ennestään olemassa 

Edellisiin moodeihin voidaan vielä yhdistää t -tekstimuoto tai b -binäärimuoto. Tekstimuoto on oletus.

## Sanakirjan tallennus JSON-tiedostoksi

```python

# Luodaan tiedosto
file_to_use = open('kuntoilijat.json', 'x')
file_to_use.close() # Suljetaan tiedosto operaation jälkeen

# Kirjotetaan tiedostoon JSON-objekti
file_to_use = open('kuntoilijat.json', 'w')
json.dump(jumppari, file_to_use) # Muutetaan sanakirja JSON-muotoon ja tallennetaan 
file_to_use.close() # Suljetaan tiedosto

Perinteisellä tavalla toteutettuna lukuoperaatio on seuraava:

# Luetaan JSON-objekti tiedostosta
file_to_use = open('kuntoilijat.json', 'r')
data = json.load(file_to_use)
file_to_use.close()
print(data)

# Lisätään toinen JSON-objekti tiedoston loppuun
```
## Tiedoston lisääminen with-rakenteen avilla
seuraavassa esimerkissä on käytetty 'with' -rakennetta, joka huolehtii automaattisesti tiedoston sulkemisesta ja
muistin siistimisestä kirjoitusoperaation jälkeen:

```python
# Lisätään toinen JSON-objekti tiedoston loppuun
with open('kuntoilijat.json', 'a') as file_to_use:
    json.dump(jumppari2, file_to_use)
```

## Useamman sanakirjan tallennus JSON-tiedostoksi
sanakirjoista voi muodostaa listan. Listaa puolestaan voi käyttää pinona, josta saadaan ensimmäisenä sinne viimeksi lisätty sanakirja.
Luodaan rakenne asia, seuraavasti:

```python
#  Luodaan tyhjä lista pino perustaksi
jumppari_lista = []
# Määritellään Python-sanakirja
jumppari = {'nimi': 'Erkki', 'Pituus': 171, 'Paino': 75.5}
jumppari2 = {'nimi': 'Essi', 'Pituus': 165, 'Paino': 61.2}

# Lisätään jumpparit listaan
jumppari_lista.append(jumppari)
jumppari_lista.append(jumppari2)

print(jumppari_lista)

json_jumppari = json.dumps(jumppari)

print(json_jumppari)

with open('kuntoilijat.json', 'w') as file_to_use:
    json.dump(jumppari_lista, file_to_use, indent=4)

with open('kuntoilijat.json', 'r') as file_to_use:
    read_data = json.load(file_to_use) # luetaan data
    last_data = read_data.pop() # pomitaan pinon viimeinen alkio
    print(last_data)
```

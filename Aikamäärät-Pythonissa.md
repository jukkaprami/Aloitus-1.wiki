# Päivämäärät ja kellonajat
Python ei suoraan sisällä päivämäärä-kellonaika tietotyyppiä. Ne saa käyttöön pythonin perusasennukseen kuuluvan kirjaston avulla.

``` python
# Esimerkkejä päivämäärien, tiedostojen ja JSON-tietojen käytöstä

import datetime

# Päiväyksen muodostaminen

year = 2023
month = 3
day = 17

date = datetime.datetime(year, month, day)

print(date)
```

## Kuluva päivä ja kellonaika

```python
# Kuluvan päivän ja kellonajan selvittäminen
just_now = datetime.datetime.now()
print(just_now)
```

## Funktio joka laskee päivämäärien eron päivinä

```python
# Aika ero kahden päivämäärän välillä

# Funktio joka laskee päivämäärien eron päivinä

def datediff(d1, d2):
    d1 = datetime.datetime.strptime(d1, "%Y-%m-%d")
    d2 = datetime.datetime.strptime(d2, "%Y-%m-%d")
    return abs((d2 - d1).days)

ero = datediff('2023-03-17', '2023-01-20')
print(ero)
```

## Lasketaan kellon aikojen ero tunneissa

```python
def timediff(t1, t2):
    t1 = datetime.datetime.strptime(t1, "%H:%M:%S")
    t2 = datetime.datetime.strptime(t2, "%H:%M:%S")
    seconds =  abs((t2 - t1).seconds) # only secons and microseconds are supported
    hours = seconds / 3600
    return hours

kesto = timediff('10:00:00' , '14:30:00')
print(kesto)
```

[Stack Overflor hints](https://stackoverflow.com/questions/8419564/difference-between-two-dates-in-python)

[wc3school hints](https://www.w3schools.com/python/python_datetime.asp)
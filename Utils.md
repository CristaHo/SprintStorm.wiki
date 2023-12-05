# Utils
Listaan tähän mitä kaikkea projektin `src/utils` kansiossa on.

# Config
`src/utils/config.py` sisältää kaiken ympäristömuuttujien hallinnan. 

## Muuttujat
Tässä on kaikki muuttujat, joita on mahdollista käyttää `config.py`n kautta. Moduli `config.py` lukee tiedot alla olevien nimien mukaisista ymparistömuuttujista, ja niitä on mahdollista käsitellä modulin funktioiden kautta.

Muuttujat:
* `ENVIRONMENT`
    * Kuvaa sen hetkistä ympäristöä. Voi olla joko `production`, `development`, `staging` tai `testing`. Kaikki eri ympäristöt eivät välttämättä tee mitään, mutta tärkein ero on `production` vai jokin muu. Se vaikuttaa esimerkiksi kumpaa tietokanta urlia käytetään.
* `POSTGRES_URL`
   * Tuotannossa käytettävän tietokannan url. Jos `ENVIRONMENT` on `production` niin tämä url palautetaan. ([Miten muodostaa url](https://stackoverflow.com/a/20722229))
* `TEST_POSTGRES_URL`
   * Testaukseen ja kehittämiseen käytettävä url. Jos `ENVIRONMENT` on joku muu, niin tämä url palautetaan. Saa tehdä ns. mitä haluaa. Alustaa pöydät ja sitä rataa.
* `PORT`
   * Missä portissa sovellus suoritetaan. Ei vaikuta tuotantoon, sillä se toimii eri suoritusmenetelmällä kuin lokaalisti suoritettu.

# Database
Tämän kautta on mahdollista saada tietokanta käyttöön sovelluksessa. Tämä onnistuu
```python
from src.utils.database import db
```
jonka jälkeen on mahdollista `db` muuttujaa käyttämällä tehdä tietokantakutsuja, esim
```python
from sqlalchemy import text
from src.utils.database import db

sql = text("SELECT * from book")
db.session.execute(sql)
```
## HUOM
Jos tietokantakysely tekee jotain muutoksia kantaan, MUISTA KUTSUA 
```python
db.session.commit()
```

# Logging
Tämän kautta on mahdollista toteuttaa sovelluksen lokitusta. Tämä toimii hieman paremmin kuin `print()`, sillä tulostukseen sisältyy myös aika ja lokituksen taso.

Lokitus-moduulia on mahdollista käyttää
```python
from src.utils.logging import log

log.info("Hi")
log.debug("Hello")
log.warning("Hi again")
log.error("Hii :)")
```
Tuotannossa olisi suositeltavaa, että ei olisi `print`-lauseita, vaan `log.<level>`-lauseita.
# Toinen harjoitteluprojekti: TODO-sovellus

Tehdään yksinkertainen TODO-sovellus Djangolla.

## Ominaisuudet

1. Tehtävät tallennetaan tietokantaan
2. Tehtäviä voi lisätä, poistaa ja muokata Django Admin -käyttöliittymästä
3. Tehtävälistaus näytetään etusivulla

Kun olet saanut ensimmäiset kolme ominaisuutta tehtyä,
niin voit jatkaa lisäominaisuuksilla alta:

4. Tehtävällä on otsikon lisäksi kuvaus ja "tehty"-totuusarvo (boolean)
5. Yksittäisellä TODO-tehtävällä oma sivu, jossa näytetään tehtävän kuvaus
   - Etusivulta on linkit jokaisesta TODO-tehtävästä niiden omalle sivulleen
6. Tehdyt TODO-tehtävät yliviivataan listauksessa (eli kun tehty=True)

7. TODO-tehtävän sivulla käytetään Djangon templateja (katsotaan tätä ma 4.10.2021)

## Ohjeita

### Ensimmäiset askeleet

Näillä ohjeilla pääset alkuun TODO-sovelluksen kanssa.

1. Mene GitHubin etusivulle ja tee uusi projekti "New"-napista

   - Syötä projektille nimi, esim. "todo-app"
   - Valitse julkinen tai yksityinen
   - Lisää README ja gitignore
   - Valitse gitignore-pohjaksi Python
   - Paina lopuksi "Create Project"

2. Kloonaa projekti GitHubista omalle koneelle

   - "Code"-napin takaa löytyy "Open with GitHub Desktop"

3. Avaa projekti Visual Studio Codessa

   - GitHub Desktopissa on nappi "Open in Visual Studio Code". Paina sitä.

4. Luo venv

   - Avaa VS Codessa Terminal-ikkuna ja kirjoita sinne:
     ```sh
     python -m venv venv
     ```

5. Varmista että venv on VS Codessa aktiivinen

   - Luo projektiisi jokin Python-tiedosto, esim. `main.py`, jotta
     VS Code tunnistaa projektin Python-projektiksi
   - VS Coden pitäisi sanoa, että se löysi venv-hakemiston ja kysyä
     että aktvoidaanko se.  Valitse "Yes"
   - Venvin aktiivisuus näkyy alhaalta siniseltä riviltä tekstistä
     "Python VER 64-bit ('venv': venv)"
   - Jos VS Code ei itse löydä venv-hakemistoa, niin aktivoi venv itse...
   - Avaa uusi Terminal-ikkuna ja varmista, että promptissa on
     vihreä teksti `(venv)` 

6. Asenna Django venviin
   ```sh
   pip install django
   ```

7. Tee Django-projekti
   ```sh
   django-admin startproject todomanager
   ```

8. Aja migraatiot
   ```sh
   cd todomanager
   python manage.py migrate
   ```
   missä `todomanager` on siis edellisessä kohdassa käytetty nimi

9. Luo ylläpitokäyttäjä

   ```sh
   python manage.py createsuperuser
   ```

   - Voit käyttää mitä vaan käyttäjätunnusta, esim. "admin"
   - Email-kentän voi jättää tyhjäksi
   - Salasanaksi voi laittaa myös mitä vain, esim. "admin"
   - HUOM. Salasanakenttään kirjoittaessa näytölle ei tulostu mitään

10. Tarkista, että pääset Django Admin -käyttöliittymään

    - Käynnistä Djangon kehitysserveri:
      ```sh
      python manage.py runserver
      ```
    - Mene runserverin tulostamaan linkkin (ctrl+klikkaus)
    - Lisää osoitteen loppuun `/admin/`
    - Koko osoite on siis http://127.0.0.1:8000/admin/

11. Luo models.py
    ```python
    from django.db import models

    class Tehtava(models.Model):
        otsikko = models.CharField(max_length=200)

        def __str__(self):
            return self.otsikko
    ```

12. Lisää sovelluksesi INSTALLED_APPS:iin
    - Avaa `settings.py` ja etsi `INSTALLED_APPS`-kohta
    - Lisää listan loppuun oman appisi nimi, esim. "todomanager"
    - Tallenna
    
    Sovellus pitää olla INSTALLED_APPS:ssa, jotta Django osaa etsiä
    uusia modeleita siitä, esim. migraatioita luodessa.

13. Luo migraatiot

    ```sh
    python manage.py makemigrations todomanager
    ```

    - *Vinkki 1*: Edellisen komennon saa painamalla ylänuolta
    - *Vinkki 2*: Älä sulje terminaali-ikkunaa, joka on oikeassa hakemistossa
      niin et joudu ajamaan `cd`-komentoa uudelleen

14. Aja migraatiot

    ```sh
    python manage.py migrate
    ```

15. Luo admin.py

    ```python
    from django.contrib import admin

    from .models import Tuote

    class TehtavaAdmin(admin.ModelAdmin):
        fields = ["nimi", "hinta"]

    admin.site.register(Tehtava, TehtavaAdmin)
    ```

16. Katso että pääset muokkaamaan tehtäviä Django Adminissa

    - **HUOM!** runserver pitää käynnistää uudestaan, että
      Django huomaa uuden admin.py-tiedoston

### Django Debug Toolbar

Django Debug Toolbar on hyödyllinen apuväline, jonka voit asentaa
osaksi Django-projektia.  Sen asentaminen tapahtuu seuraavasti:

1. Asenna `django-debug-toobar`-paketti virtuaaliympäristöön.

   HUOM! Varmista, että olet venv:ssä, eli vihreä `(venv)`-teksti
   on näkyvissä rivin alussa, ennen kuin kirjoitat komennon.

   ```sh
   pip install django-debug-toolbar
   ```

2. Tee seuraavat muutokset `settings.py`-tiedostoon:

   * JS-mimetyyppi (tarvitaan vain Windows-ympäristössä):
     ```python
     import mimetypes
     mimetypes.add_type('application/javascript', '.js')
     ```

   * Sisäisten IP:eiden lista:
     ```python
     INTERNAL_IPS = ['127.0.0.1']
     ```
 
   * Lisää `debug_toolbar`-sovellus `INSTALLED_APPS`-listaan:
     ```python
     INSTALLED_APPS = [
         ...
         'debug_toolbar',
     ]
     ```

   * Lisää `DebugToobarMiddleware` `MIDDLEWARE`-listan **alkuun**:
     ```python
     MIDDLEWARE = [
         'debug_toolbar.middleware.DebugToolbarMiddleware',
         ...
     ]
     ```

3. Lisää debug-toolbar `urls.py`-tiedostoon:
   ```python
   import debug_toolbar
   from django.urls import include, path
 
   urlpatterns = [
       ...
       path('__debug__/', include(debug_toolbar.urls)),
   ]
   ```

4. Lataa jokin sivuistasi uudelleen selaimessa painamalla **CTRL + F5**.
   Pelkkä sivun lataaminen uudelleen ei välttämättä riitä vaan vaaditaan
   tuo CTRL lisäksi.

HUOM!  Sivun lähdekoodissa pitää olla `<body>` ja `</body>`, jotta
debug-toolbar toimisi.


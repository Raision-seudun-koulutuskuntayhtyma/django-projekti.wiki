# Toinen harjoitteluprojekti: TODO-sovellus

Tehdään yksinkertainen TODO-sovellus Djangolla.

## Ominaisuudet

1. Tehtävät tallennetaan tietokantaan
2. Tehtäviä voi lisätä, poistaa ja muokata Django Admin -käyttöliittymästä
3. Tehtävälistaus näytetään etusivulla

## Ohjeita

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
   missä "todomanager" on siis edellisessä kohdassa käytetty nimi

9. Luo ylläpitokäyttäjä
   ```sh
   python manage.py createsuperuser
   ```
   - Voit käyttää mitä vaan käyttäjätunnusta, esim. "admin"
   - Email-kentän voi jättää tyhjäksi
   - Salasanaksi voi laittaa myös mitä vain, esim. "admin"
   - HUOM. Salasanakenttään kirjoittaessa näytölle ei tulostu mitään

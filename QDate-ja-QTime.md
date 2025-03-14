# Päivämäärävalisin 

QtDesingnerissa on *Dae Edi* elementti ('QDateEdi'), johon voidaan syöttää päivämääriä. Elementin lisäominaisuuksista se saadaan muuttettua kalenterikontrolliksi valitsemalla **calendarPopup**-valinta.

Kalenterikontrollista valittuun päivämäärää voidaan lukea seuraavasti

```python
    # OHJELMOIDUT SLOTIT
    # ------------------

    # Päivämäärävalitsimen metodi
    def getDate(self):
        pythonDate = self.ui.dateEdit.date().toPython() # Python päivä 2025-03-06
        osDefaultDate = self.ui.dateEdit.date().toString() # Käyttöjärjestelmän oletusmuoto Thu Mar 6 2025
```
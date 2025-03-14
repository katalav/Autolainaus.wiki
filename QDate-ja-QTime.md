# Päivämäärävalisin ja kellonajanvalitsin

QtDesingnerissa on *Dae Edi* elementti ('QDateEdi'), johon voidaan syöttää päivämääriä. Elementin lisäominaisuuksista se saadaan muuttettua kalenterikontrolliksi valitsemalla **calendarPopup**-valinta.

Kellon aikoja voidaan valita **Time Edit** -Elementillä ('QtimeEdit').

![image](https://github.com/user-attachments/assets/42f1cb7a-b597-4f57-b29d-01c9fbd8f478)



Kontrollista valitut päivämäärät ja kellonajat voidaan lukea seuraavasti:

```python
    # OHJELMOIDUT SLOTIT
    # ------------------

    # Päivämäärävalitsimen metodi
    def getDate(self):
        pythonDate = self.ui.dateEdit.date().toPython() # Python päivä 2025-03-06
        osDefaultDate = self.ui.dateEdit.date().toString() # Käyttöjärjestelmän oletusmuoto Thu Mar 6 2025
```
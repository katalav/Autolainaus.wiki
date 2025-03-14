# Päivämäärävalisin ja kellonajanvalitsin

QtDesingnerissa on *Dae Edi* elementti ('QDateEdi'), johon voidaan syöttää päivämääriä. Elementin lisäominaisuuksista se saadaan muuttettua kalenterikontrolliksi valitsemalla **calendarPopup**-valinta.

Kellon aikoja voidaan valita **Time Edit** -Elementillä ('QtimeEdit').

![image](https://github.com/user-attachments/assets/42f1cb7a-b597-4f57-b29d-01c9fbd8f478)



Kontrollista valitut päivämäärät ja kellonajat voidaan lukea seuraavasti:

```python
        # OHJELMOIDUT SIGNAALIT
        # ---------------------
        
        self.ui.dateEdit.dateChanged.connect(self.getDate) # Päivämäärä
        self.ui.timeEdit.timeChanged.connect(self.getTime) # Kellonaika
        
   
    # OHJELMOIDUT SLOTIT
    # ------------------
    # Päivämäärävalitsimen metodi
    def getDate(self):
        date = self.ui.dateEdit.date().toPython() # -> objektina 2025-03-06
        self.ui.dateLabel.setText(str(date)) # Muutetaan merkkijonoksi ja päivitetään indikaattoria

    # Kellonaikavalitsimen metodi
    def getTime(self):
        time = self.ui.timeEdit.time().toPython() # -> objektina 06:00:00
        self.ui.timeLabel.setText(str(time)) # Muutetaan merkkijonoksi ja päivitetään indikaattoriksi

```
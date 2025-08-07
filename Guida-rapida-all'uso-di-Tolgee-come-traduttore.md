

### **1. Accesso alla piattaforma**

* Visitare il sito: [https://clima-tolgee.arpa.veneto.it/](https://clima-tolgee.arpa.veneto.it)
* Accedere con le proprie credenziali
* Selezionare il progetto di riferimento dalla dashboard (nel nostro caso "arpav")
<img width="1085" height="395" alt="image" src="https://github.com/user-attachments/assets/e44abe5c-98d6-458e-9bb9-3039914ca1ac" />


---

### **2. Scelta della lingua**
<img width="1315" height="775" alt="image" src="https://github.com/user-attachments/assets/3e132017-8c12-4efe-9c81-bfc4aa33decf" />

* Ogni progetto può includere più lingue
* Selezionare la lingua di destinazione su cui si desidera lavorare (inglese o italiano)

---


### **3. Traduzione tramite strumenti integrati**

* Fare clic su un campo di traduzione per modificarlo
* Tolgee può fornire suggerimenti da:

  * Traduzione automatica (es. DeepL, Google Translate)
  * Memoria di traduzione (riutilizzo di traduzioni precedenti)
  * Glossari o contesto (se configurati)
* È possibile accettare un suggerimento o modificare manualmente

---

### **4. Funzionalità aggiuntive**

* **"Auto-translate all"**: compila automaticamente tutti i campi non tradotti con traduzione automatica
* **Vista contesto**: se disponibili, vengono mostrati screenshot o esempi d’uso per aiutare la comprensione
* **Ricerca e filtri**: per individuare rapidamente chiavi specifiche o contenuti non tradotti

---

### **5. Salvataggio e revisione**

* Fare clic su **"Salva"** dopo aver inserito una traduzione
* Se si dispone delle autorizzazioni, è possibile contrassegnare la traduzione come **"Revisionata"**
* È possibile aggiungere commenti per chiarimenti o discussioni con altri traduttori

--- 
### **6. Deploy**

Per la messa in produzione, essendo l'url clima-tolgee dietro VPN è necessario sostituire i file nel deployment. 
* Esportare i file di traduzioni
<img width="254" height="572" alt="image" src="https://github.com/user-attachments/assets/2ef63467-2c9f-4193-a925-5b32714f486d" />

* Cliccare Export
<img width="657" height="392" alt="image" src="https://github.com/user-attachments/assets/ae546bf2-6a4c-458f-802b-31792eb6b281" />

* Il file risultante è un file zip con due file en.json e it.json.
  * en.json va salvato in src\locales\en\translation.json
  * it.json va salvato in src\locales\ir\translation.json

Fatte queste modifiche può essere riavviato il deploy e il sistema risulta aggiornato con le traduzioni corrette.



# Coltivazione Bonsai – pubblicazione su Firebase

Cartella del progetto: `coltivazione-bonsai`. Stesso metodo di Registro ore / Centro Estetico / Appuntamenti Veterinario.

## 1. Progetto Firebase (una volta sola)
1. Console Firebase → **Aggiungi progetto** (es. `coltivazione-bonsai`). Il piano gratuito Spark basta.
2. **Authentication** → Metodo di accesso → attiva **Email/password**. In *Utenti* crea il tuo account
   (oppure crealo dall'app con "Crea un account").
3. **Firestore Database** → Crea database (modalità produzione, regione `eur3` o `europe-west`).
4. Impostazioni progetto → *Le tue app* → **Web (</>)** → copia l'oggetto `firebaseConfig`.

## 2. Configurazione
Apri `public/index.html`, cerca `window.FIREBASE_CONFIG` e incolla i valori
(apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId).
Finché `apiKey` è vuota l'app gira in **modalità prova** (dati solo nel browser).

## 3. Pubblicazione
Dalla cartella del progetto (quella con `firebase.json`):
```
firebase use --add                     # scegli il progetto appena creato
firebase deploy --only hosting,firestore:rules   # pagina + regole di sicurezza insieme
```

## Note
- Le foto vengono ridotte (max ~1400 px) e salvate in Firestore: niente Cloud Storage,
  che dal 2026 richiede il piano a pagamento Blaze.
- Sul telefono: apri l'indirizzo dell'app e "Aggiungi a schermata Home" per averla come app.
- Avvisi: notifiche quando l'app è aperta/installata + esportazione .ics nel calendario del telefono
  (Calendario → Esporta) per avere gli avvisi anche ad app chiusa.
- Backup: Impostazioni → Esporta backup (JSON), comprese le foto.

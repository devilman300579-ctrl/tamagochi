# Tama per Android

## Ottenere l’APK senza installare nulla (GitHub)
1. Crea un account su github.com e un nuovo repository (anche privato).
2. Carica tutti i file di questa cartella, compresa la cartella nascosta `.github`: "Add file" > "Upload files" e trascina il contenuto. Se `.github` non si carica, crea a mano il file `.github/workflows/build.yml` con "Add file" > "Create new file" e incolla il contenuto.
3. Vai nella scheda "Actions", scegli "Compila APK" e premi "Run workflow".
4. Dopo 5-10 minuti apri l’esecuzione completata e scarica "tama-apk" in fondo alla pagina.
5. Estrai lo zip, copia `app-debug.apk` sul telefono e installalo (consenti le origini sconosciute). Alla prima apertura, scelto l’animale, accetta le notifiche.

## Con Android Studio
```
npm install
npx cap add android
npx cap sync android
npx cap open android
```
Poi in Android Studio: Build > Build APK(s). Dopo `cap add`, aggiungi in `AndroidManifest.xml` i permessi POST_NOTIFICATIONS, VIBRATE e RECEIVE_BOOT_COMPLETED.

## Comandi vocali
Il pulsante "Parla" ascolta una frase: "dai da mangiare", "gioca", "vai a dormire", "pulisci", "come stai?". Il Tama risponde anche a voce; il pulsante con l’altoparlante attiva o disattiva la voce. Con Android Studio aggiungi in `AndroidManifest.xml` anche il permesso RECORD_AUDIO e `<queries><intent><action android:name="android.speech.RecognitionService"/></intent></queries>`.

## Ritmo di gioco
Nell’app il Tama ha fame circa ogni 12 ore, si annoia dopo circa 17, ha bisogno di una pulita dopo circa 18 e ha sonno dopo circa 31. Gli avvisi arrivano quindi circa 2 volte al giorno, con suono e vibrazione. Se lo lasci solo, il tempo passa fino a 3 giorni.

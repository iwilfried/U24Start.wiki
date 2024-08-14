const admin = require('firebase-admin');
const fs = require('fs');

// Firebase Admin SDK initialisieren
const serviceAccount = require('c:\\Users\\User\\Documents\\flutter\\u24testhero-5caf7b29a6fa.json'); // Ihr Firebase Service Account Key
admin.initializeApp({
  credential: admin.credential.cert(serviceAccount),
  databaseURL: "https://<your-database-name>.firebaseio.com"
});

const db = admin.firestore();

// JSON-Datei lesen
const jsonData = JSON.parse(fs.readFileSync('data.json', 'utf8'));







```
// Daten in Firestore importieren
async function importData() {
  try {
    const batch = db.batch();

    jsonData.FragenAntworten.forEach((item, index) => {
      const docRef = db.collection('FragenAntworten').doc(`karte_${index}`);
      batch.set(docRef, item);
    });

    await batch.commit();
    console.log('Daten erfolgreich importiert.');
  } catch (error) {
    console.error('Fehler beim Importieren der Daten:', error);
  }
}

importData();
```
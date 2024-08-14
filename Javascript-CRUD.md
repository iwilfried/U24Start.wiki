Um mehrere Dokumente in einer Firestore-Sammlung zu erstellen und zu verwalten, kannst du die folgenden Schritte befolgen:

## 1. Firestore einrichten
Stelle sicher, dass du Firestore in deinem Firebase-Projekt aktiviert hast.

## 2. Firestore SDK installieren
Wenn du eine Webanwendung verwendest, installiere das Firebase SDK:

npm install firebase

## 3. Verbindung zur Firestore-Datenbank herstellen
Hier ist ein Beispiel, wie du Firestore in deiner Anwendung initialisieren kannst:

```
import { initializeApp } from "firebase/app";
import { getFirestore, collection, addDoc } from "firebase/firestore";

const firebaseConfig = {
  // Deine Firebase-Konfigurationsdaten
};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);
```
## 4. Dokumente erstellen
Um mehrere Dokumente in einer Sammlung zu erstellen, kannst du die addDoc-Funktion verwenden. Hier ist ein Beispiel:

```
async function createDocuments() {
  const fragenCollection = collection(db, "fragen");

  const fragen = [
    { frage: "Was ist die Hauptstadt von Deutschland?", antwort: "Berlin" },
    { frage: "Was ist 2 + 2?", antwort: "4" },
    { frage: "Was ist der größte Ozean der Welt?", antwort: "Pazifik" }
  ];

  for (const f of fragen) {
    try {
      const docRef = await addDoc(fragenCollection, f);
      console.log("Dokument erstellt mit ID: ", docRef.id);
    } catch (e) {
      console.error("Fehler beim Hinzufügen des Dokuments: ", e);
    }
  }
}

createDocuments();
```
## 5. Dokumente abrufen
Um alle Dokumente aus einer Sammlung abzurufen, kannst du die getDocs-Funktion verwenden:

````
import { getDocs } from "firebase/firestore";

async function getDocuments() {
  const fragenCollection = collection(db, "fragen");
  const querySnapshot = await getDocs(fragenCollection);
  
  querySnapshot.forEach((doc) => {
    console.log(`${doc.id} => `, doc.data());
  });
}

getDocuments();
```
## 6. Dokumente aktualisieren
Um ein Dokument zu aktualisieren, kannst du die updateDoc-Funktion verwenden:

```
import { doc, updateDoc } from "firebase/firestore";

async function updateDocument(docId, newData) {
  const docRef = doc(db, "fragen", docId);
  
  try {
    await updateDoc(docRef, newData);
    console.log("Dokument aktualisiert");
  } catch (e) {
    console.error("Fehler beim Aktualisieren des Dokuments: ", e);
  }
}

// Beispielaufruf
updateDocument("deineDokumentenID", { antwort: "Neue Antwort" });
```
## 7. Dokumente löschen
Um ein Dokument zu löschen, kannst du die deleteDoc-Funktion verwenden:

import { doc, deleteDoc } from "firebase/firestore";

async function deleteDocument(docId) {
  const docRef = doc(db, "fragen", docId);
  
  try {
    await deleteDoc(docRef);
    console.log("Dokument gelöscht");
  } catch (e) {
    console.error("Fehler beim Löschen des Dokuments: ", e);
  }
}

// Beispielaufruf
deleteDocument("deineDokumentenID");
````

**Fazit**
Mit diesen Schritten kannst du mehrere Dokumente in einer Firestore-Sammlung erstellen, abrufen, aktualisieren und löschen. Achte darauf, die richtigen Berechtigungen in deiner Firestore-Datenbank zu setzen, um den Zugriff auf die Daten zu steuern.
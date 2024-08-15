# Begründung für die Wahl des Backends und der Technologie für die Lernkarten‐App (Nutzwertanalyse)

## Warum wir nicht den Schulserver nutzen.
Die Nutzung eines Schulservers bringt eine Reihe von Herausforderungen mit sich, darunter komplizierte Zugriffsrechte, Abhängigkeit von IT-Administratoren, eingeschränkte Flexibilität und potenzielle Sicherheitsrisiken. Diese Faktoren können die Effizienz und Benutzerfreundlichkeit beeinträchtigen, insbesondere in einer Schulumgebung, in der **einfache und schnelle Lösungen** benötigt werden. 

In vielen Fällen kann eine **Cloud-basierte Lösung** daher eine **attraktivere** Option sein, da sie diese Probleme oft minimiert oder vollständig beseitigt.

## Unsere Entscheidung
### Technologie
_Die Wahl einer **Progressive Web App (PWA)** mit **Firebase Firestore als Backend** ist die optimale Lösung für die Schule. Diese Technologie ermöglicht es, eine kosteneffiziente, leicht zugängliche und erweiterbare Lern-App zu erstellen. Die App kann ohne Installation direkt im Browser genutzt werden, bietet volle Funktionalität auch in der Basisversion und kann schrittweise erweitert werden. Die einfache Wartung, die Möglichkeit zur Datenanalyse und die geringen Entwicklungskosten machen diese Lösung perfekt für das begrenzte Budget und die Bedürfnisse der Schule.

Durch die Nutzung von Service Workern und Caching kann eine **PWA** eine **voll funktionsfähige Offline-Erfahrung **bieten. Das macht PWAs besonders attraktiv für Anwendungen, bei denen der Offline-Zugriff eine wichtige Rolle spielt, wie z. B. bei einer Flashcard-App für Schüler, die auch ohne Internetverbindung lernen möchten._

### 1. Finanzielle Effizienz:
Kostenloses Hosting und Datenbank: 
Wir haben uns für Firebase Firestore als Backend entschieden, da es im kostenlosen Spark-Plan genügend Ressourcen bietet, um die Anforderungen der App abzudecken. Damit entfallen Hosting-Kosten, und die Schule kann das Backend ohne finanzielle Belastungen nutzen.
Minimale Programmierkosten: Durch die Nutzung von Open-Source-Technologien und Cloud-Diensten werden die Entwicklungskosten signifikant gesenkt. Fertige Komponenten und professionelle Entwicklungsumgebungen ermöglichen eine zügige Umsetzung, wodurch die Programmierkosten weiter reduziert werden.

### 2. Einfacher Zugang und hohe Benutzerakzeptanz:
Keine Installation erforderlich: 
Die App wird als Progressive Web App (PWA) entwickelt, die direkt über den Browser genutzt werden kann. Es ist keine Installation notwendig, was die Akzeptanz bei den Nutzern, insbesondere den Schülern und Lehrern, erhöht. Die App kann durch Scannen eines QR-Codes aufgerufen werden, was den Zugang extrem einfach macht.
Kein Login: Um den Zugang so einfach wie möglich zu gestalten, wird auf eine Login-Funktion verzichtet. Dies spart Zeit und erhöht die Nutzungsfreundlichkeit.

### 3. Erweiterbarkeit und Flexibilität:
Stufenkonzept: 
Die App wird in Stufen entwickelt, beginnend mit den grundlegendsten Funktionen (Stufe 1). So wird die App schnell nutzbar und kann schrittweise erweitert werden, je nach den zukünftigen Bedürfnissen der Schule.
Einfache Erweiterung: Neue Fragen und Inhalte können einfach über das Backend hinzugefügt werden. Die App ist flexibel und kann ohne großen Aufwand erweitert werden, um z.B. zusätzliche Lerninhalte, Kategorien oder interaktive Funktionen zu integrieren.

### 4. Gute Dokumentation und einfache Wartung:
Professionell dokumentiert: Firebase und die eingesetzten Technologien sind gut dokumentiert, was die Wartung und zukünftige Erweiterungen erleichtert. Die Schule kann bei Bedarf auch eigene IT-Mitarbeiter einbeziehen, um die App zu pflegen oder zu erweitern.
Leichte Updates: Updates der App können ohne großen Aufwand direkt über die Cloud bereitgestellt werden, sodass keine manuelle Installation auf den Geräten der Nutzer notwendig ist.

### 5. Interaktive und mobile Nutzung:
Mobile-First Ansatz: 
Die App ist für die Nutzung auf mobilen Geräten optimiert, was der bevorzugten Nutzungsweise der Schüler entspricht. Dies gewährleistet eine hohe Nutzerzufriedenheit.
Interaktivität: Die App bietet interaktive Lernkarten, die es den Schülern ermöglichen, eigenständig und flexibel zu lernen.

### 6. Marketing und Auswertungen:
Marketing-Daten: 
Firebase bietet integrierte Analyse-Tools, mit denen Nutzungsstatistiken und Interaktionen ausgewertet werden können. Diese Daten können genutzt werden, um die App weiter zu optimieren und gezielte Marketingmaßnahmen durchzuführen.

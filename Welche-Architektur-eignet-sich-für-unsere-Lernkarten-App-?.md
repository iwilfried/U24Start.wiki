Für eine App, die 1000 Fragen und Antworten verwalten soll und sich an eine Schule richtet, bietet Firestore als Teil einer serverlosen Architektur viele Vorteile, insbesondere wenn man die geringe Wartung, die Echtzeit-Fähigkeiten und die einfache Skalierung berücksichtigt. In Kombination mit Firebase Hosting kann dies eine sehr kosteneffiziente und einfach zu implementierende Lösung sein, die die Anforderungen einer Schule gut erfüllt. Wenn hingegen stärkere Strukturierung und komplexe Abfragen notwendig sind, könnte eine relationale Datenbank in Betracht gezogen werden, allerdings auf Kosten einer höheren Wartung und Administrationsaufwand.

**Hybridlösung** (z.B. Kombination von **Firestore und Firebase Hosting**)
Beschreibung: Eine Kombination aus Firestore für die Datenverwaltung und Firebase Hosting für die Bereitstellung der Web-App.
**Vorteile:**
Kombiniert die Vorteile von Firestore und einer einfachen Bereitstellung der Web-App.
Leichtgewichtig: Gut geeignet für eine **PWA (Progressive Web App)**, die einfach über das Web zugänglich ist.
Einfaches Deployment: Firebase Hosting ermöglicht schnelles Deployment und einfache Updates.
**Nachteile:**
Begrenzte Kontrolle: Weniger Kontrolle über die Infrastruktur im Vergleich zu einer vollständig selbst gehosteten Lösung.

![image](https://github.com/user-attachments/assets/a9b32a11-8efa-4ce7-8136-667c53a5b48b)

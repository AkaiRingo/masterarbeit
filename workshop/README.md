# Workshop: Anwendungsbeispiel: Kubernetes, you are the workload

## Lernziele

Nach Abschluss des Workshops sollen die Teilnehmenden:

- Ein Verständnis über grundlegende Kubernetes Ressourcen und deren Anwendung besitzten
- Ressourcen in Kubernetes inspizieren können
- Helm Charts konfigurieren und deployen können

## Voraussetzungen

- Installation der [HIER](https://github.com/AkaiRingo/masterarbeit/tree/main?tab=readme-ov-file#vorraussetzungen)
  beschrieben Software

## Agenda

|          Zeit | Thema                                                   | Format               |
|--------------:|---------------------------------------------------------|----------------------|
| 11:00 – 11:10 | 1) Vorstellung, Zielsetzung, Einführung                 | Vortrag              |
| 11:10 – 11:30 | 2) Kubernetes (Eigenschaften, Architektur, Komponenten) | Vortrag / Diskussion |
| 11:30 – 11:40 | Pause                                                   |                      |
| 11:40 – 12:20 | 3) Praktischer Teil                                     | Hands-on             |
| 12:20 – 12:30 | 4) Abschluss & Feedback                                 | Diskussion           |

## Inhalte

### 1. Einführung

- Gesamtübersicht des Projektes
- Bestellprozess (Sequenzdiagram)

### 2. Kubernetes
#### Eigenschaften
- Orchestrator für containerisierte Anwendungen
- Deklarative Konfiguration
- Skalierung
- Lastenverteilung
- Fehlertoleranz (Self-Healing)
- Automatisierung
#### Architektur
- Control Plane
- Node
- Pod
#### Komponenten
- Deployment
- Service
- Namespace
- ConfigMap
- Horizontal Pod Autoscaler
#### Kubectl
- Grobe Übersicht der wichtigsten Befehle
#### Helm
- Paketmanager für Kubernetes

### 3. Praktischer Teil

ALLE AUFGABEN KÖNNEN EBENFALLS MIT `K9S` DURCHGEFÜHRT WERDEN!

#### Übungen

##### Aufgabe 1: Wieso läuft mein Pod nicht?

**Ziel:**
Fehlerbehebung bei einem nicht startenden Pod.

**Aufgabe:**
1. Finden Sie den Namen eines Pods im Namespace `target` für den order-service heraus:  
   `kubectl get pods -n target`
2. Untersuchen sie die Logs des nicht startenden Pods mit dem Befehl:  
   `kubectl logs <pod-name> -n target`
3. Untersuchen Sie die Events des Pods mit dem Befehl:  
   `kubectl describe pod <pod-name> -n target`

**Erwartetes Ergebnis:**
Der Fehler wurde identifiziert.

Hint: 
1. Der Pod befindet sich im `ImagePullBackOff` Status.
2. Das Image des Order-Service hat einen falschen Tag

##### Aufgabe 2: ImagePullBackOff beheben

**Ziel:**
Beheben des `ImagePullBackOff` Fehlers.

**Aufgabe:**
1. Editieren Sie das Deployment des order-service im Ordner `deploy/helm/shop`:
2. Aktuallisieren Sie das Helm Release mit dem Befehl:  
   `helm upgrade target ./shop -n target`
3. Überprüfen Sie, ob der Pod erfolgreich gestartet wurde:  
   `kubectl get pods -n target`

Hint: 
1. Das Deployment erhält seine Konfiguration aus der `values.yaml` Datei im `deploy/helm/shop` Verzeichnis.
2. Für den helm Befehl müssen Sie im Verzeichnis `deploy/helm` sein.

##### Aufgabe 3: Swagger UI aufrufen

**Ziel:**
Aufrufen der Swagger UI des order-service.

**Aufgabe:**
1. Finden Sie den Service des order-service heraus:  
   `kubectl get svc -n target`
2. Erstellen Sie eine Port-Forwarding Verbindung zum order-service:  
   `kubectl port-forward svc/order-service 8081:80 -n target`
3. Rufen Sie die Swagger UI im Browser auf:  
   `http://localhost:8081/swagger/index.html`

**Erwartetes Ergebnis:**  
Die Swagger UI des order-service ist im Browser sichtbar.

##### Aufgabe 4: Delete Pod

**Ziel:**  
Manuelles Löschen eines Pods und Beobachtung des Verhaltens.

**Aufgabe:**
1. Identifizieren Sie einen laufenden Pod im Namespace `target`:  
   `kubectl get pods -n target --watch &`  
    `&` führt den Befehl im Hintergrund aus, damit Sie den nächsten Befehl eingeben können.
2. Löschen Sie den Pod mit dem Befehl:  
   `kubectl delete pod <pod-name> -n target`
3. Beobachten Sie, wie Kubernetes den Pod neu erstellt.

**Erwartetes Ergebnis:**  
Der gelöschte Pod wird automatisch neu erstellt, um die gewünschte Anzahl von Replikaten aufrechtzuerhalten.

### 4. Diskussion

- Reflexion der Ergebnisse
- Offene Fragen
- Erfahrungsaustausch


## Abschluss

- Zusammenfassung der Kernerkenntnisse

## Feedback

- Feedbacksammlung (z. B. mündlich, Formular).
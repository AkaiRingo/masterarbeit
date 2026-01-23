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
- Skalierung
- Lastenverteilung
- Fehlertoleranz (Self-Healing)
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

**Learning**
- Verständnis für die Fehlersuche bei nicht startenden Pods.
- Verwendung von `kubectl logs` und `kubectl describe` zur Fehlerdiagnose.

##### Aufgabe 2: ImagePullBackOff beheben

**Ziel:**
Beheben des `ImagePullBackOff` Fehlers.

**Aufgabe:**
1. Editieren Sie das Deployment des order-service im Ordner `deploy/helm/shop`:
2. Aktuallisieren Sie das Helm Release mit dem Befehl:  
   `helm upgrade target ./shop -n target` (Aus dem Verzeichnis `deploy/helm` aufrufen)
3. Überprüfen Sie, ob der Pod erfolgreich gestartet wurde:  
   `kubectl get pods -n target --watch`

**Erwartetes Ergebnis:**  
Der Pod des order-service läuft erfolgreich.

**Learning**
- Verständnis für Helm Charts und deren Konfiguration.
- Anwendung von `helm upgrade` zur Aktualisierung von Deployments.

##### Aufgabe 3: Swagger UI aufrufen

**Ziel:**
Aufrufen der Swagger UI des order-service.

**Aufgabe:**
1. Finden Sie den Service des order-service heraus:  
   `kubectl get svc -n target`
2. Erstellen Sie eine Port-Forwarding Verbindung zum order-service:  
   `kubectl port-forward svc/order-service 8081:80 -n target`
3. Rufen Sie die Swagger UI im Browser auf:  
   `http://localhost:8081/swagger`

**Erwartetes Ergebnis:**  
Die Swagger UI des order-service ist im Browser sichtbar.

**Learning**
- Verständnis für Kubernetes Services.
- Anwendung von Port-Forwarding zur lokalen Verbindung mit einem Service.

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

**Learning**
- Verständnis für die Selbstheilungsmechanismen von Kubernetes.
- Anwendung von `kubectl delete` zum "Entfernen" von Ressourcen.

##### Aufgabe 5: Eine eigene Anwendung deployen

**Ziel:**  
Deployment einer eigenen Anwendung in Kubernetes mit Helm.

**Aufgabe:**
1. Erstellen Sie ein neues deployment mit dem NGINX Image in dem Ordner `deploy/helm/shop/templates
   - Datei `nginx-deployment.yaml` mit folgendem Inhalt:
   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: nginx-deployment
     labels:
       app: nginx
   spec:
     replicas: 1
     selector:
       matchLabels:
         app: nginx
     template:
       metadata:
         labels:
           app: nginx
       spec:
         containers:
         - name: nginx
           image: nginx:latest
           ports:
           - containerPort: 80
   ````
2. Erstellen Sie eine neue Datei `nginx-service.yaml` mit folgendem Inhalt:
   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: nginx-service
   spec:
     selector:
       app: nginx
     ports:
       - protocol: TCP
         port: 80
         targetPort: 80
   ```
3. Aktualisieren Sie das Helm Release mit dem Befehl:  
   `helm upgrade target ./shop -n target` (Vorrausgesetzt Sie sind im Verzeichnis `deploy/helm`)
4. Überprüfen Sie, ob der NGINX Pod erfolgreich gestartet wurde:  
   `kubectl get pods -n target`
5. Überprüfen Sie, ob der NGINX Service erfolgreich erstellt wurde:  
   `kubectl get svc -n target`
6. Rufen Sie die NGINX Startseite im Browser auf:
   - Erstellen Sie eine Port-Forwarding Verbindung zum nginx-service:  
     `kubectl port-forward svc/nginx-service 8082:80 -n target`
   - Rufen Sie die NGINX Startseite im Browser auf:  
     `http://localhost:8082`

**Erwartetes Ergebnis:**  
Die NGINX Startseite ist im Browser sichtbar.

**Learning**
- Verständnis für das Erstellen und Deployen eigener Anwendungen in Kubernetes.
- Anwendung von Helm zur Verwaltung von Kubernetes Ressourcen.

##### Hinweise
##### Aufgabe 1
1. Der Pod befindet sich im `ImagePullBackOff` Status.
2. Das Image des Order-Service hat einen falschen Tag

##### Aufgabe 2
1. Das Deployment erhält seine Konfiguration aus der `values.yaml` Datei im `deploy/helm/shop` Verzeichnis.
2. Für den helm Befehl müssen Sie im Verzeichnis `deploy/helm` sein.

### 4. Diskussion

- Reflexion der Ergebnisse
- Offene Fragen
- Erfahrungsaustausch

## Feedback

- Feedbacksammlung (z. B. mündlich, Formular).
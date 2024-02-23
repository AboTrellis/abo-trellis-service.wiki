**Was?**

Evaluation unserer Hastings Lösung. Beinhaltet den Laufzeit für den Service (Computing) und die Datenhaltung (DB).

**Warum?**

Benötigt wird eine kostengünstige und ressourcenschonende Lösung für das Hosting unseres Dienstes.

***
## Kriterien

Für die Evaluation der unterschiedlichen Hosting Lösungen sollen in erster Linie Serverless Funktions/Container Lösungen untersucht werden, da das Ziel ist möglichst Ressourcen schonend (ohne Nutzung läuft der Service läuft) und - bei geringerer Nutzungslast - möglichst kostengünstig zu sein.<br>
Dabei sind vor allem folgende Kriterien Relevant:
* Startzeit - da einige Dienste eine zu Lange cold start time haben
* Vendor Lock-in - Wenn es nicht möglich ist unsere Software selbst oder anderweitig zu hosten, können wir bei Wachstum (wegen dem Preis) nicht zu einem anderem Anbieter wechseln. Außerdem wäre damit für die Solawis nicht möglich, falls gewünscht, die Software selbst zu betreiben.
* Software-Stack - Welchen Stack können/müssen wir nutzen?
* Preis - da wir einer Solawi den Betrieb der Software möglichst günstig ermöglichen wollen.

## Hosting Lösungen

### Azure
Computing: Container Apps<br>
DB: Azure SQL Database Serverless

**Stack**<br>
Mit Docker freie Auswahl. Z.B. Spring boot + thymeleaf oder quarkus mit Qute

### Cloudflare
proprietär und Vendor Lock-in? Node.js support?
Computing: Cloudflare Workers
DB: D1?

**Stack**<br>
Unterstützt nur JavaScript*. Als Server node.js + ejs

## Vergleich

| Hosting Platform 	| Service                          	| Info 	| Startzeit 	| Vorteile 	| Nachteile 	| Preis 	|
|------------------	|----------------------------------	|------	|-----------	|----------	|-----------	|-------	|
| Azure            	| Computing: Container Apps<br>DB: 	|      	| 5-20 sek  	|          	|           	|       	|
| AWS              	| AWS Lambda                       	|      	|           	|          	|           	|       	|
| Google           	| Cloud Run                        	|      	|           	|          	|           	|       	|
| Cloudflare       	| Cloudflare Workers               	|      	|           	|          	|           	|       	|

## Entscheidung

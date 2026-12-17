# Lastenheft — IDA Zero Trust Reference

**Version:** 0.1.1  
**Status:** Draft – nach kritischem Review überarbeitet; Annahme ausstehend  
**Autor:** Entwurf zur Abstimmung im IDA-Projekt, **Datum:** 2026-12-16.

## 1. Zweck und Geltungsbereich

IDA Zero Trust Reference ist eine quelloffene Referenzanwendung für die gemeinsame Nutzung der Frameworks von IDA —
Identity Driven Architecture. Sie weist nach, dass fachlich autorisierte Zugriffe über die Grenzen von Identity
Governance, Network Access Governance und Privileged Access Governance hinweg gesteuert, überprüft und wirksam
entzogen werden können.

Das Projekt ist eine integrierende Anwendung, keine vierte Fachdomäne und kein weiteres allgemeines Framework.
Es verwendet die veröffentlichten Verträge von Open IAM, Open NET, Open PAM und dem Business Logic Framework (BLF).
Fachliche Entscheidungen verbleiben bei den fachlich zuständigen Frameworks. Die Referenzanwendung koordiniert
die erforderlichen Teilentscheidungen und technischen Schritte für einen konkreten Zugriff. Externe Systeme setzen
die Zugriffe durch; die Referenzanwendung ersetzt diese Systeme nicht.

[ida-compliance][ida-arch] ist die projektübergreifende Quelle für Kontrollen, Gap-Analyse,
Verantwortungsabgrenzung und gemeinsame Abnahmekriterien. Die fachlich-technischen Sollverträge stehen
ausschließlich in den jeweils zuständigen Lastenheften, angenommenen CRs und daraus abgeleiteten öffentlichen
Verträgen. Die Referenz setzt diese im definierten Profil um und liefert konkrete ausführbare Nachweise.
Sie führt weder ein zweites Kontrollmodell noch eine parallele projektübergreifende Gap-Analyse oder
Compliance-Freigabe. Neue oder ungeklärte Vertragsanforderungen werden mit Evidenz an die zuständigen
Fachprojekte und bei kontrollübergreifender Relevanz an ida-compliance zurückgemeldet. Ein lokaler
Profilnachweis ändert keine kanonische Kontrolle und keinen fachlichen Vertrag.

Der Schwerpunkt liegt auf Infrastruktur einschließlich ihrer Administrations- und Steuerungsebenen. Der Besitz eines
gültigen Identitätsnachweises, die Herkunft aus einem internen Netz, eine bereits erteilte Rolle, ein erfolgreich
abgesendeter Auftrag oder ein positiver Zielsystemstatus allein begründen keine ausreichende Zugriffsfreigabe.
Die Sicherheitszusagen beziehen sich ausschließlich auf nachweislich beherrschte Zugriffspfade, Ressourcen, Versionen,
Betriebsprofile und Sicherheitsgrenzen.

### 1.1 Liefergegenstand

- Eine ausführbare Kotlin/JVM-Referenzanwendung mit nachvollziehbarer gemeinsamer Komposition der IDA-Frameworks.
- Eine deklarativ konfigurierte Beispieldomäne mit menschlichen und nichtmenschlichen Identitäten, Zielbindungen,
  Ressourcen, Zugriffsanträgen, Freigaben, Trust-Signalen und Zugriffslebenszyklen.
- Reproduzierbare Testumgebungen, versionsgebundene Integrationsprofile und ein durchgängiger Abnahmenachweis
  mit realen externen Systemen und unabhängigen Beobachtungen tatsächlicher Zugriffswirkungen.
- Beispielhafte Betriebs-, Wiederherstellungs- und Integrationsdokumentation einschließlich Sicherheitsgrenzen.
- Eine maschinenlesbare Zuordnung der eigenen Anforderungen, ihrer Abnahmetests und ihrer Nachweise zu den
  einschlägigen Anforderungen der Fachprojekte und der IDA-Compliance-Matrix.

Die Plattform-, Werkzeug- und Produktauswahl, Portsignaturen, Datenmodelle, Komponentenaufteilung sowie
Implementierungsverfahren sind Gegenstand der nachfolgenden Spezifikation und Architekturentscheidungen.
Dieses Lastenheft formuliert Anforderungen an beobachtbare Fähigkeiten und deren Grenzen.

### 1.2 Abnahmeprofile und vorgeschlagener Umfang

| Profil                         | Verbindlicher Umfang nach Annahme dieses Entwurfs                                                                                                                                                           |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Kernprofil REF-CORE            | Gemeinsame IAM-, NET-, PAM- und BLF-Komposition; reale Identitäts- und Trust-Quellen; reale Kubernetes-, Linux- und separate Netzwerk-Ziele; dynamische Durchsetzung; Negativ-, Entzugs- und Restore-Tests. |
| Gehärtetes Profil REF-HARDENED | Kernprofil mit unabhängigem Managementbereich, voneinander getrennten privilegierten Ausführungsbereichen und Nachweisen begrenzter Kompromittierungswirkung.                                               |
| Zusatzprofil REF-CLOUD         | Mindestens ein realer Cloud-IAM- und Netzwerk-Enforcement-Pfad; nur bei tatsächlichem Nachweis als unterstützt ausweisen.                                                                                   |
| Zusatzprofil REF-LEGACY        | Klassisches Ziel, beispielsweise Verzeichnisdienst, Datenbank oder Fachanwendung mit eigenem Berechtigungsmodell; nur bei tatsächlichem Nachweis als unterstützt ausweisen.                                 |

REF-CORE ist die zuerst angestrebte, eigenständig abnehmbare Referenzkomposition. REF-HARDENED baut darauf
auf und besitzt eine separate Profilabnahme. Beide bleiben der vorgeschlagene Pflichtumfang des vollständigen
Referenzliefergegenstands; ob beide in derselben Veröffentlichung nachgewiesen sein müssen, ist ZTR-OD-01
vorbehalten. REF-CLOUD und REF-LEGACY sind optionale Erweiterungen. Keine Profilabnahme ist Voraussetzung
für die unabhängige Freigabe der Frameworks. Ein Bericht über REF-CORE darf daher nicht als
Nachweis vollständiger Cloud- oder Legacy-Abdeckung ausgegeben werden. Ein Zusatzprofil kann zusätzlich freigegeben
werden, wenn alle für seine beanspruchte Garantie einschlägigen Anforderungen und Tests erfüllt sind.

Eine simulierte Umgebung dient der Entwicklung, Contract-Prüfung und deterministischen Fehlereinjektion. Sie ersetzt
kein reales Abnahmeprofil. Die Produktauswahl ist offen; die vorgeschlagenen Profile sind vor Annahme zu bestätigen.
Freigaben betreffen konkrete, überprüfte Kombinationen und keine generelle Eignung sämtlicher Installationen eines
Produkts. Eine Installation der Referenzanwendung ist nicht automatisch ein produktionsfähiges Zero-Trust-System.

### 1.3 Fachliche und technische Abhängigkeiten

| Externe Voraussetzung  | Verantwortlicher Liefergegenstand                                                                                                       |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Open IAM               | Identitätslebenszyklus, Identitätszuordnung, Rollen, Berechtigungen, Governance und IAM-Provisionierung.                                |
| Open NET               | Fachliche Kommunikationsberechtigungen, Netzwerk-Sollzustände und Netzwerk-Governance.                                                  |
| Open PAM               | Zeitlich und sachlich begrenzte privilegierte Grants, Credential- und Session-Governance, Notfallzugriff.                               |
| BLF                    | Deklarative Regeln und Prozesse, Policy, Security, Audit, Persistenz sowie veröffentlichte Portverträge.                                |
| BLF-CR PROV            | Fachdomänenunabhängige Provisionierung einschließlich Abgleich, Verifikation und Wiederaufnahme.                                        |
| BLF-CR SEC             | Providerneutrale kryptografische Identitätsnachweise, Vertrauensanker und Sperrstände.                                                  |
| BLF-CR PDP             | Dynamische Entscheidungen, Trust-Signale, Auflagen, laufende Neubewertung und PEP-Verträge.                                             |
| Ziel- und Quelladapter | Real nachgewiesene Fähigkeiten der konkreten Produkte, Versionen und Konfigurationen.                                                   |
| ida-compliance         | Kanonisches Kontrollmodell, Gap-Analyse, Verantwortungsabgrenzung und gemeinsames Abnahmeprofil; keine notwendige Runtime-Abhängigkeit. |

Die drei BLF-CRs sind zum Stand des Entwurfs vorgeschlagen, nicht angenommen oder als implementiert nachgewiesen.
Open NET und Open PAM befinden sich in der Anforderungsphase. Das Lastenheft setzt die spätere Bereitstellung
kompatibler, angenommener und implementierter öffentlicher Verträge voraus. Fehlende Fähigkeiten werden als Abhängigkeit oder Änderungsbedarf des verantwortlichen Projekts
ausgewiesen. Sie werden weder durch eine zweite fachliche Engine noch durch direkte Schreibzugriffe auf die
Fachpersistenz umgangen. Eine Simulation wird als solche gekennzeichnet und begründet keinen realen Funktionsnachweis.

Die gemeinsame Komposition verlangt keine gegenseitige Pflichtabhängigkeit von Open IAM, Open NET und Open PAM.
Die vorhandene eigenständige Einbettbarkeit der Frameworks bleibt unverändert. Dieses Lastenheft ändert deren
Anforderungen nicht. Konflikte sind in den jeweils kanonischen Quellen zu klären. Der vorliegende Entwurf
nimmt keine CRs an und erklärt keine der offenen Fähigkeiten für bereits verfügbar. Für jede Pflichtfähigkeit
weist die Matrix nach Abschnitt 7.3 deren Vertrag, Status, Zuständigkeit und tatsächliche Verfügbarkeit aus.
Eine technische Lücke bleibt blockierend, bis ein freigegebener Vertrag und der erforderliche Nachweis vorliegen.
Ein Referenzprofil darf gegenüber dem kanonischen Vertrag einen engeren Zugriffsschutz verlangen, jedoch weder
dessen native Semantik ändern noch eine nicht belegte Framework-Funktion behaupten.

### 1.4 Sicherheitsumfang und Nicht-Ziele

Die Referenzanwendung weist Zero-Trust-Governance für definierte Zugriffspfade nach, nicht die Vertrauensunwürdigkeit
aller Infrastrukturkomponenten. Insbesondere zählt ein kompromittierter Zieladministrator oder ein kompromittierter
Policy Enforcement Point (PEP) nicht allein deshalb als beherrscht, weil IDA die erwartete Konfiguration auslesen kann.

Der Kubernetes-API-Server und etcd bilden besonders privilegierte Vertrauensgrenzen. Weder RBAC noch mTLS, Attestierung
oder die Provisionierung von Kommunikationsregeln allein garantieren die Integrität eines kompromittierten API-Servers
oder die Vertraulichkeit von etcd-Daten. Das Projekt behauptet keine grundlegende Änderung des Kubernetes-
Vertrauensmodells, keine byzantinische Fehlertoleranz und keinen vollständigen Schutz vor einem Angreifer mit
uneingeschränkten Rechten in einer Vertrauensdomäne.

## 2. Stakeholder

| Stakeholder                                     | Interesse und Verantwortung                                                                        |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Auftraggeber / Projekt-Owner                    | Lieferumfang, Risikoprofil, messbare Grenzen und Abnahme freigeben.                                |
| Fachliche Ressourcenverantwortliche             | Zweck, Zugriffsumfang, Kritikalität, Verantwortung und Genehmigung definieren.                     |
| Identitäts- und Berechtigungsverantwortliche    | Identitätslebenszyklus, Zuordnungen, Rollen und Rezertifizierung verantworten.                     |
| Netzwerk- und PAM-Verantwortliche               | Kommunikations- und Privilegienfreigaben, technische Grenzen und Entzug verfolgen.                 |
| Security Architecture / Security Owner          | Trust-Quellen, zulässige Nachweise, Durchsetzungsprofile und Sicherheitsgrenzen freigeben.         |
| Plattformbetreiber                              | Externe Systeme betreiben, Bypass verhindern, Betriebsgrenzen und Wiederherstellung sicherstellen. |
| SOC / Incident Response                         | Sicherheitsereignisse, Exposition, Eskalation und Wiederzulassung bearbeiten.                      |
| Integratoren und Adapterentwickler              | Ports implementieren, Fähigkeiten belegen, Versionen und Konfigurationen dokumentieren.            |
| Revisor / Compliance-Verantwortliche            | Unabhängige nachvollziehbare Nachweise prüfen; keine pauschalen Compliance-Aussagen ableiten.      |
| Zugriffsberechtigte Personen und Workload-Owner | Nachvollziehbar begrenzte Zugriffe erhalten und bei Bedarf beantragen.                             |
| Maintainer der IDA-Frameworks                   | Kanonische fachliche und technische Verträge pflegen und fehlende Voraussetzungen klären.          |

Ein Stakeholder kann mehrere organisatorische Rollen einnehmen, sofern vorgeschriebene Funktionstrennung und
Selbstfreigabeschutz gewahrt bleiben. Die Verantwortung für technische Garantien liegt bei den Komponenten und
Betreibern, die sie tatsächlich durchsetzen.

## 3. Funktionale Anforderungen

Die Begriffe beschreiben beobachtbare fachliche Konzepte, keine vorgegebenen Klassen, Tabellen oder Protokollformate.
Alle Akzeptanzkriterien gelten im vereinbarten Abnahmeprofil. Die allgemeinen Mechanismen der Frameworks
sind über die Vertragsbezüge in Abschnitt 7.6 referenziert; ihre dortigen normativen Details werden hier
nicht neu festgelegt. Beschrieben werden die erwartete Integrationswirkung, die konkrete Profilgrenze und
das Prüforakel; bei abweichender nativer Fachsemantik gilt der kanonische Vertrag und ein unvereinbarer
Pflichtnachweis bleibt blockiert. Bei negativen Fällen darf die Abweisung nicht durch
einen alternativen Driving Port, veraltete Freigaben oder unmittelbare Zielzugriffe innerhalb des beanspruchten
Schutzumfangs umgangen werden.

### LH-FA-01 — Gemeinsame, versionsgebundene Framework-Komposition

**Beschreibung:** Die Referenzanwendung bindet Open IAM, Open NET, Open PAM und BLF gemeinsam über freigegebene
öffentliche Verträge ein. Die Frameworks behalten ihre fachliche Autorität. Deklarative Regeln, Identitätsverwaltung,
Policy-Auswertung, Trust-Verifikation, Provisionierung und Audit werden nicht als parallele Implementierungen
nachgebaut. Die Komposition meldet ihre Komponentenstände, Abhängigkeiten und benötigten Fähigkeiten. Fehlende,
inkompatible oder nicht freigegebene Pflichtfähigkeiten verhindern betroffene Schreibzugriffe beziehungsweise
Zugriffsfreigaben. Die Anwendung darf einen eingeschränkten Diagnosebetrieb eindeutig als solchen ausweisen.

Das Kompositionsprofil enthält eine gegen die kanonischen Vertragsstände geprüfte Fähigkeitsmatrix
(Abschnitt 7.3). Der Rule Editor ist, falls eingebunden, ausschließlich Werkzeug zur Bearbeitung
deklarativer Regeln; Prüfung, Aktivierung und Auswertung verbleiben bei den autoritativen Verträgen. Die
Freigabe eines Frameworks oder seines Contract-Tests hängt nicht von der ZTR-Profilabnahme ab.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: kompatible Framework-Versionen mit geprüften Verträgen. Wenn: die Komposition initialisiert
  wird. Dann: die vorgesehenen domänenübergreifenden Anwendungsfälle stehen über ihre autorisierten Schnittstellen
  bereit.
- **Boundary:** Gegeben: eine zusätzliche Zielbindung wird aktiviert. Wenn: ihre Kompatibilität geprüft wird.
  Dann: nur nachgewiesen geeignete Fähigkeiten werden freigegeben; unabhängige bestehende Bindungen bleiben nutzbar.
- **Negative:** Gegeben: die generische BLF-Provisionierung oder eine erforderliche Security-Fähigkeit fehlt. Wenn:
  ein darauf angewiesener Zugriff beantragt wird. Dann: keine Freigabe und kein ersetzender Direktzugriff auf das Ziel.

- **Zusätzlicher Prüffall:** Fehlt ein veröffentlichter Port zur geforderten dynamischen Invalidierung,
  bleibt die betroffene reale Profilabnahme blockiert, auch wenn ein Simulator den Ablauf zeigt. Die
  eigenständige Framework-Nutzung bleibt möglich.

**Out-of-Scope:** Änderung der eigenständigen Nutzbarkeit der Frameworks oder Auslagerung des BLF in ein eigenes Repo.

---

### LH-FA-02 — Domänenübergreifende Identitäts- und Ressourcenreferenzen

**Beschreibung:** Die Anwendung korreliert fachliche Identitäten, technische Principals, Zielkonten, Workloads, Dienste,
Netzwerkendpunkte, privilegierte Ressourcen, Berechtigungen und Zielbindungen über stabile, mandantengebundene,
typisierte Referenzen. Fachobjekte verbleiben in der zuständigen Domäne. Eine Referenz umfasst hinreichenden
Namensraum und Geltungsbereich, sodass identische lokale Kennungen unterschiedlicher Ziele, Aussteller oder
Mandanten nicht als dasselbe Objekt behandelt werden.

Verantwortliche, zugehörige fachliche Identität und Ressourcenzuordnung sind nachvollziehbar und unterliegen
autorisierter Änderung. Der authentisierte Principal, das fachliche Subjekt und ein gegebenenfalls technisch
verwendetes Zielkonto werden unterschieden. Eine Stellvertretung oder gemeinsame Verwendung eines Zielkontos
erfordert eine autorisierte, nachgewiesene Bindung. Nicht autorisierte Selbstzuordnung und Mehrdeutigkeit begründen
keine Freigabe. Referenzänderung und Auflösung bestehender Zuordnungen lösen die Bewertung betroffener Zugriffe aus.

Für SoD-Prüfungen werden mehrere Principals einer fachlichen Person und die im IAM-Vertrag zugeordneten
verantworteten Dienstidentitäten entsprechend der kanonischen Personengleichheit berücksichtigt. Eine neue
technische Objektinstanz mit wiederverwendeter lokaler Kennung ist nicht allein aufgrund der
Namensgleichheit als aktuelle Freigabebindung nachgewiesen.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: eine Workload besitzt eine zugeordnete Identität, einen Owner, einen ServiceAccount,
  einen Endpunkt und eine Zielressource. Wenn: ein Zugriff bewertet wird. Dann: seine Teilvoraussetzungen werden
  derselben nachweislich gebundenen fachlichen Identität zugeordnet.
- **Boundary:** Gegeben: zwei Cluster besitzen gleichnamige ServiceAccounts. Wenn: die Referenzen aufgelöst werden.
  Dann: beide bleiben aufgrund ihres Ziel- und Mandantenkontexts unterscheidbar.
- **Negative:** Gegeben: eine fremde, nicht autorisierte oder widersprüchliche Zuordnung. Wenn: ein Antrag gestellt
  wird. Dann: keine Freigabe über diese Zuordnung und keine Offenlegung fremder Daten.

**Out-of-Scope:** Zentraler Ersatz der fachlichen Bestandsmodelle oder vollständige CMDB.

---

### LH-FA-03 — Inventar, Kritikalität und Schutzumfang

**Beschreibung:** Für jeden beanspruchten Zugriffspfad werden die geschützte Ressource, relevante Datenflüsse,
zulässige Zugangswege, kritische Alternativwege, zuständige PEPs, Zielbindungen, Owner und Kritikalität erfasst.
Externe Inventare oder eine CMDB dürfen über dokumentierte Zuordnungen eingebunden werden. Beobachtete technische
Ressourcen werden von fachlich autorisierten Ressourcen unterschieden. Nicht verwaltete Ressourcen, fremde Regeln,
nicht einsehbare Bereiche und unvollständiges Inventar bleiben sichtbar.

Ein Abnahmeprofil benennt ausdrücklich, welche Pfade und Zugriffsklassen unter IDA-Governance stehen und welche
außerhalb liegen. Eine Freigabe eines geschützten Pfads setzt voraus, dass die geforderten Zugangskontrollen nicht
durch bekannte alternative Pfade umgangen werden können. Nicht nachweisbare Vollständigkeit darf nicht als
vollständige Isolation ausgewiesen werden.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: ein erfasster Dienst mit ausgewiesener Kritikalität und verwaltetem Zugriffspfad. Wenn:
  das Schutzprofil ausgewertet wird. Dann: notwendige Kontrollen, PEPs und Verantwortliche sind zugeordnet.
- **Boundary:** Gegeben: ein zusätzlicher Zugangspfad ist unbekannt oder nicht prüfbar. Wenn: die Freigabe bewertet
  wird. Dann: der höhere Schutzanspruch wird nicht als nachgewiesen ausgewiesen.
- **Negative:** Gegeben: ein kontrollierter Pfad ist wirksam gesperrt, ein bekannter unkontrollierter Alternativpfad
  erlaubt aber denselben geschützten Zugriff. Wenn: das Profil verifiziert wird. Dann: kein Bestehen der beanspruchten
  Schutzgarantie, Meldung der Exposition.

**Out-of-Scope:** Universelle automatische Ermittlung sämtlicher Netze, Assets oder Angriffswege.

---

### LH-FA-04 — Fachliche Zugriffsanträge und Funktionstrennung

**Beschreibung:** Personen und autorisierte Workloads oder deren Verantwortliche können einen Zugriff auf eine
geschützte Ressource mit Zweck, Aktionen, zeitlichem Umfang und gegebenenfalls erforderlichen Bedingungen beantragen.
Der Antrag führt zu den benötigten IAM-, NET- und PAM-Entscheidungen; deren fachliche Schutzgrenzen sind nicht
durch die Komposition übersteuerbar.

Die Zuordnung eines Antrags zu benötigten Teilentscheidungen ist deklarativ und versioniert. Die Freigabe
berücksichtigt domänenübergreifende Konflikte: einzeln zulässige Berechtigungen können in Kombination unzulässig
sein. Selbstfreigabe, nicht autorisierte Stellvertretung, Umgehung durch alternative Ports und einseitige Erweiterung
mandantenübergreifender Verwaltungsrechte werden verhindert. Fachliche Ausnahmeverfahren bleiben auf ausdrücklich
autorisierten Umfang und Gültigkeit beschränkt und ersetzen keine zwingenden technischen Schutzgrenzen.

Die Referenz prüft den für den Zugriff maßgeblichen kombinierten Berechtigungsumfang entsprechend IDA-03 und
dem autorisierten Modell mit den Fachentscheidungen und der dynamischen BLF-Policy. Die Kombination einzeln
gültiger Fachzuweisungen wird nicht pauschal als unzulässiger IAM-Zustand behandelt; entscheidend ist die
untersagte tatsächliche kombinierte Zugriffswirkung. Mehrere Principals einer Person, die ihr nach den
IAM-Verträgen zugeordneten Dienstidentitäten und alternative kontrollierte Ports sind einzubeziehen.
Konkurrierende Anträge und bereits eröffnete Zugriffe dürfen zusammen keine im Profil verbotene Wirkung
ermöglichen. Der aktuelle kombinierte Stand muss vor Eröffnung und bei relevanter Änderung nachweisbar sein.
Kann der notwendige gemeinsame Schutz mit öffentlichen Verträgen und unabhängiger Durchsetzung nicht
nachgewiesen werden, bleibt der betroffene Pfad gesperrt und die Profilabnahme blockiert. Eine atomare
fachdomänenübergreifende Zuweisungsinvariante wird nicht unterstellt.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: ein Administrator beantragt eine begrenzte Clusterwartung. Wenn: die zuständigen
  Verantwortlichen nach den geltenden Regeln freigeben. Dann: alle erforderlichen fachlichen Teilfreigaben sind
  nachvollziehbar korreliert; eine technische Eröffnung ist noch nicht allein daraus abgeleitet.
- **Boundary:** Gegeben: dieselbe Person darf eine IAM-Zuweisung und eine Netzwerkregel einzeln freigeben, die
  Kombination ist nach dem Modell unzulässig. Wenn: beide Teilfreigaben vorliegen. Dann: keine Gesamtfreigabe.
- **Negative:** Gegeben: Selbstfreigabe, fremde Mandantenkennung, fehlende PAM-Freigabe oder abgelaufene Genehmigung.
  Wenn: die Zugriffseröffnung beantragt wird. Dann: Verweigerung mit auditierbarem Grund.

- **Zusätzlicher Prüffall:** Zwei Anträge sind einzeln zulässig, ihre gleichzeitige tatsächliche Nutzung ist
  unzulässig; zusätzlich wird ein alternativer Principal derselben Person oder eine von ihr verantwortete
  Dienstidentität verwendet. Bei konkurrierender Freigabe darf die verbotene Kombination an keinem erfassten
  Pfad wirksam werden. Möglicherweise weiter bestehende einzelne Fachzuweisungen bleiben korrekt
  ausgewiesen.

**Out-of-Scope:** Zweite Governance- oder Workflow-Engine neben den IDA-Frameworks.

---

### LH-FA-05 — Abschluss des Identitätslebenszyklus und Rezertifizierung

**Beschreibung:** Fachliche Änderungen in Open IAM, insbesondere Eintritt, Wechsel, Suspendierung, Austritt und
Wegfall der Verantwortung für eine technische Identität, werden auf die davon abhängigen laufenden oder geplanten
Zugriffe abgebildet. Neue Freigaben berücksichtigen den aktuellen Identitätszustand. Die Komposition koordiniert
fällige Neubewertung und Entzüge der betroffenen NET-, PAM- und IAM-Wirkungen gemäß autorisierter Regeln.

Rezertifizierungen der einzelnen Domänen werden in einem gemeinsamen Abnahmefall zusammengeführt. Verantwortliche,
Solltermin, tatsächlicher Abschluss und Änderungsbedarf sind nachvollziehbar. Ausbleibende Überprüfungen werden nach
dem fachlich festgelegten Verfahren behandelt. Ein in IAM entzogenes Recht gilt nicht allein dadurch als am
Zielsystem entzogen.

Das Profil dokumentiert eine Zuordnung von fachlichem Ereignis, nativem Lebenszyklus und autorisierter
externer Policy-Wirkung. Bei Wegfall der verantwortlichen Person einer IAM-Dienstidentität gelten IAM
LH-FA-49 b) und die dortigen Zuweisungs-/Verlängerungssperren: Die Dienstidentität und ihre bestehenden
IAM-Zuweisungen bleiben nach diesem Vertrag grundsätzlich aktiv. Die deklarative Referenz-Policy verlangt
für die im Profil entsprechend geschützten Zugriffe eine wirksame aktuelle verantwortliche Zuordnung; deren
Wegfall invalidiert diese Zugriffe, ohne die IAM-Identität automatisch zu deaktivieren oder Zuweisungen
unautorisiert zu löschen. Die Rückkehr der Person allein stellt die Zuordnung nicht wieder her.

Sicherheitssperre, fachlicher Rollenentzug, Rezertifizierungsüberfälligkeit, Bedarfsauslauf und Grant-Ablauf
werden getrennt behandelt. IAM LH-FA-32/37/42 gilt unverändert: Überfällige Rezertifizierung allein bewirkt
standardmäßig keinen automatischen Entzug; konfigurierte automatische Entzüge können nach Restore oder
Mandantensperre ausgesetzt sein. Open NET und Open PAM behalten ihre eigenen Bedarfs- und Grant-Lebenszyklen
einschließlich der vorgesehenen Ablaufgrenzen. Die Referenz zeigt diese Zustände und setzt unabhängig davon
die autorisierte Zugriffs-Policy und die technischen Sicherheitsgrenzen durch.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: eine zugriffsberechtigte Person scheidet aus. Wenn: ihr IAM-Zustand entsprechend geändert
  wird. Dann: betroffene Zugriffe werden invalidiert, ihre Entzüge koordiniert und pro Ziel verifiziert.
- **Boundary:** Gegeben: eine Netzwerkregel dient zusätzlich einer weiterhin berechtigten Workload. Wenn:
  der erste Bedarf entfällt. Dann: nur der entfallene Bedarf wird zurückgenommen; die berechtigte Teilnutzung bleibt
  erhalten.
- **Negative:** Gegeben: ein suspendierter Principal besitzt einen noch nicht abgelaufenen Grant. Wenn: er einen
  neuen Zugriff eröffnen will. Dann: keine Freigabe; der alte Grant übersteuert die Suspendierung nicht.

- **Zusätzlicher Prüffall:** Die verantwortliche Person scheidet aus. IAM zeigt die Dienstidentität gemäß
  LH-FA-49 weiterhin aktiv, neue Zuweisungen beziehungsweise Verlängerungen werden verweigert; der
  entsprechend geschützte Zugriff wird unabhängig invalidiert und seine tatsächliche Sperre nachgewiesen.
- **Zusätzlicher Prüffall:** Eine IAM-Rezertifizierung ohne Autoentzug wird überfällig, ein erforderlicher
  NET-Bedarf und ein PAM-Grant laufen aus. Die native IAM-Zuweisung bleibt erhalten, die erforderlichen
  Teilfreigaben sind nicht mehr gültig und die Nutzung ist gemäß Profil gesperrt. Wiederholung mit
  konfiguriertem, nach Restore oder Mandantensperre ausgesetztem IAM-Autoentzug; keine falsche Meldung
  fachlichen Entzugs.

**Out-of-Scope:** Neue IAM-Lebenszyklen oder eine eigenständige Rezertifizierungsdomäne.

---

### LH-FA-06 — Kryptografische Identitätsnachweise und Aufrufbindung

**Beschreibung:** Die Anwendung nutzt den gemeinsamen BLF-Security-Vertrag für die Prüfung von Identitätsnachweisen.
Das Kernprofil belegt mindestens eine menschliche Identität über einen externen IdP mit OIDC-Access-Token und eine
technische Identität über einen verbindungsgebundenen kryptografischen Nachweis, beispielsweise SPIFFE X.509-SVID
mit mTLS. Die weiteren verpflichtenden Nachweisprofile des angenommenen BLF-Security-Vertrags werden dort
nachgewiesen; zusätzliche Referenzprofile werden ausdrücklich ausgewiesen.

Die normativen Regeln für Nachweisbindung, Besitznachweis, Proxy-Weiterleitung und Prüfung folgen
[BLF-SEC][cr-sec]; die Referenz belegt deren tatsächliche Wirkung an ihren Eintritts- und Zielgrenzen.
Insbesondere darf kein ungesicherter Proxy-Header als Identität und kein Bearer-Nachweis als Besitznachweis
wirken. Rohcredentials sind nicht Bestandteil fachlicher Freigaben oder Entscheidungsprotokolle.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: gültige Nachweise der menschlichen und nichtmenschlichen Testidentitäten. Wenn: diese
  einen Zugriff beantragen. Dann: die Entscheidung verwendet den verifizierten und fachlich zugeordneten Principal.
- **Boundary:** Gegeben: gleichnamige Principals verschiedener autorisierter Trust Domains. Wenn: sie authentisiert
  werden. Dann: die Namensräume bleiben getrennt, bis eine ausdrücklich autorisierte Zuordnung besteht.
- **Negative:** Gegeben: falsche Audience, fremder Aussteller, abgelaufener Nachweis, fehlende Besitzbindung,
  Proxy-Header-Manipulation oder Replay außerhalb der zulässigen Bindung. Wenn: Freigabe angefordert wird.
  Dann: keine Freigabe und kein unzulässiger Zielzugriff.

**Out-of-Scope:** Eigener IdP, eigene CA, Zertifikatsausstellung oder zweite kryptografische Prüfimplementierung.

---

### LH-FA-07 — Externe Trust- und Sicherheitsinformationen

**Beschreibung:** Die Referenzanwendung bindet über den BLF-Trust-Vertrag mindestens eine reale externe Quelle
sicherheitsrelevanter Zustandsnachweise ein. Das Kernprofil berücksichtigt einen verifizierten Workload- oder
Systemintegritätsnachweis zusätzlich zur kryptografischen Identität. Das konkrete Prüfverfahren und die dadurch
tatsächlich belegten Eigenschaften sind pro Profil zu definieren. TPM-basierte Attestierung oder ein anderer
nachweislich geeigneter externer Verifier kommen in Betracht; reine Selbstauskunft genügt nicht.

Für Signalbindung, Quellautorisierung, Evidenz und Gültigkeit gelten [BLF-PDP][cr-pdp] und
[BLF-SEC][cr-sec]. Das Profil weist nach, dass tatsächlich nur die belegten Eigenschaften und
autorisierte aktuelle Signale verwendet werden; gemessene Frischegrenzen folgen LH-QA-05.
Eine Quelle darf sich nicht selbst zusätzliche Vertrauensbefugnisse erteilen.

Für jedes Profil sind minimal erforderliche Initialisierungs-, Quellprüfungs-, Recovery- und Schutzpfade mit
separater Autorisierung, authentisierter Identität und nachvollziehbarem Audit zu bezeichnen. Die Quelle und
ihre Verifikationsverbindung dürfen nicht erst von einer Entscheidung abhängen, die diese Quelle selbst als
Pflichtnachweis benötigt (PDP-CR, Neubewertung k). Vorab autorisierte, eng begrenzte Steuerungsoperationen
dienen ausschließlich ihrem Zweck. Sie ermöglichen keinen gewöhnlichen Zugriff und keine Selbsterweiterung
von Vertrauen, insbesondere keine Selbstautorisierung der initialen Trust-Konfiguration.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: eine gültige Workload-Identität und ein aktueller, an sie gebundener Integritätsnachweis.
  Wenn: die Policy ausgewertet wird. Dann: der belegte Zustand wird berücksichtigt und seine Gültigkeit begrenzt
  die Entscheidung.
- **Boundary:** Gegeben: verspätete oder erneut gelieferte Evidenz. Wenn: sie verarbeitet wird. Dann: eine erneute
  Übermittlung verlängert nicht die ursprüngliche Beobachtungsgültigkeit und hebt keine neuere Sperre auf.
- **Negative:** Gegeben: nicht autorisierte Quelle, manipulierte Bindung, falscher Mandant, abgelaufener Nachweis,
  widersprüchliche Pflichtaussage oder unterbrochene erforderliche Live-Prüfung. Wenn: Freigabe beantragt wird.
  Dann: keine darauf gestützte Erlaubnis.

- **Zusätzlicher Prüffall:** Erststart und Wiederanlauf bei nicht erreichbarem PDP beziehungsweise fehlender
  Pflichtquelle: Nur die separat autorisierten Bootstrap- und Prüfoperationen gelingen. Eine ungültige
  Bootstrap-Identität wird abgewiesen; normale Zugriffe bleiben ohne aktuelle Pflichtprüfung gesperrt.

**Out-of-Scope:** Eigenes EDR, SIEM, MDM, Attestierungsprodukt oder eigener Risikoscore als Ersatz zwingender Nachweise.

---

### LH-FA-08 — Vertrauensanker, Rotation und Sicherheitsentzug

**Beschreibung:** Zugelassene Aussteller, Trust Domains, Vertrauensanker, zulässige Nachweisprofile und Quellbefugnisse
werden gemäß den gemeinsamen BLF-Security- und Trust-Verträgen autorisiert, versioniert und auditiert verwaltet.
Kompromittierung einer Quelle, eines Principals, Schlüssels, Nachweises oder einer Trust Domain wird entsprechend
dem festgelegten Widerrufsprofil als Sicherheitsereignis verarbeitet. Die tatsächlich unterstützten Widerrufsebenen
und deren Grenzen sind dokumentiert. Kurze Gültigkeit allein ist kein Nachweis eines sofortigen Einzelwiderrufs.

Normale Rotation besitzt ein nachgewiesen begrenztes Überlappungsfenster. Notfallentzug kompromittierten Vertrauens
wird davon unterschieden. Bekannter Vertrauensentzug verhindert neue betroffene Freigaben und löst Invalidierung
und Entzugskoordination für fortdauernde Zugriffe aus. Wiederzulassung verlangt autorisierte Freigabe und frische
Nachweise, nicht allein die Rückkehr einer Quelle in den Zustand erreichbar.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: ein autorisierter Wechsel des Ausstellerschlüssels. Wenn: der neue Trust-Stand wirksam
  wird. Dann: gültige neue Nachweise werden innerhalb der vereinbarten Grenzen akzeptiert.
- **Boundary:** Gegeben: ein bestehender Zugriff während einer regulären Rotation. Wenn: das Überlappungsfenster
  endet. Dann: der alte Nachweis begründet keine längerfristige Erlaubnis.
- **Negative:** Gegeben: der Schlüssel wird als kompromittiert gesperrt und ein zuvor gültiger Nachweis erneut
  präsentiert. Wenn: Authentisierung oder Zugriffseröffnung geprüft wird. Dann: keine neue betroffene Freigabe;
  fortdauernde Zugriffe werden entsprechend ihrer nachgewiesenen Grenzen behandelt.

**Out-of-Scope:** Betrieb einer PKI, eines OCSP-Responders oder fachliche Certificate Lifecycle Governance.

---

### LH-FA-09 — Dynamische fachdomänenübergreifende Policy-Entscheidung

**Beschreibung:** Eine Entscheidung über einen konkreten Zugriff erfolgt durch die dynamische BLF-Policy unter
Berücksichtigung der verifizierten Identität, der fachlichen Teilfreigaben, des Zielkontexts, der Ressource, Aktion,
Zweckbindung und aktuellen obligatorischen Trust-Informationen. Netzwerkposition allein gewährt kein Vertrauen.
Die Komposition hält die zwingenden Schutzgrenzen der Fachdomänen aufrecht. Sie verwendet einen hinreichend
konsistenten, identifizierbaren Stand aller entscheidungsrelevanten Informationen. Unvereinbare Stände oder
nicht prüfbare Pflichtbedingungen ergeben keine ausführbare Erlaubnis.

Die kanonische Entscheidungssemantik und ihr Ausgabeformat folgen [BLF-PDP][cr-pdp]. Die Komposition
korreliert die verifizierten Eingaben, fachlichen Teilentscheidungen, Versionen, Zeiten und Auflagen.
Sie verwendet keine Simulation oder Erklärung als ausführbare Zugriffserlaubnis; die wirksame
Gültigkeitsgrenze ist höchstens die engste einschlägige, eine Entscheidung allein kein Durchsetzungsnachweis.

Die Referenz unterscheidet den aktuell wirksamen IAM-Fachwert von der Aktualität seiner
sicherheitsrelevanten Grundlagen. Gemäß IAM LH-FA-50 f) kann ein berechneter Wert bis zur Neuberechnung
fachlich weitergelten. Das ändert die native Semantik nicht. Bei sicherheitsrelevanten abgeleiteten Eingaben
muss der gemeinsame Entscheidungsvertrag den für den Zugriff notwendigen aktuellen Stand, seine
Eingangsversionen beziehungsweise autoritative aktuelle Evidenz hinreichend belegen. Eine bekannte relevante
Änderung oder nicht nachgewiesene Pflichtfrische darf den alten Fachwert nicht als gültige neue
Trust-Evidenz erscheinen lassen. Dann keine neue betroffene Erlaubnis; laufende Wirkungen werden gemäß
LH-FA-14 invalidiert und begrenzt. Fehlt hierfür der notwendige öffentliche Vertrag, ist diese Fähigkeit
eine blockierende Abhängigkeit.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: alle erforderlichen fachlichen Freigaben und ein aktueller Trust-Zustand. Wenn: ein
  Zugriff entschieden wird. Dann: ein nachvollziehbares, zweck- und zeitgebundenes Ergebnis wird ausgegeben.
- **Boundary:** Gegeben: dieselbe berechtigte Identität stellt die Anfrage aus einer anderen Netzwerkzone. Wenn:
  alle übrigen Bedingungen weiter gültig sind. Dann: der Zugriff wird nach der fachlichen Policy bewertet, nicht
  allein wegen des Netzstandorts erlaubt oder verweigert; ausdrücklich geforderte Netzwerkauflagen bleiben wirksam.
- **Negative:** Gegeben: ein zutreffendes Verbot, ausgelaufene Teilfreigabe, fehlende Pflichtevidenz, nicht
  auswertbare Regel oder unvereinbare Eingabestände. Wenn: ein Zugriff entschieden wird. Dann: keine Erlaubnis.

- **Zusätzlicher Prüffall:** Ein zugriffsrelevantes berechnetes IAM-Attribut ist noch nicht neu berechnet,
  während eine maßgebliche negative Änderung bereits bekannt ist. Der alte Fachwert bleibt gemäß IAM-Vertrag
  sichtbar, darf jedoch keinen neuen geschützten Zugriff begründen; laufende Wirkungen werden gemäß Profil
  begrenzt. Bei fehlender aktuell erforderlicher Evidenz bleibt der Schutzpfad gesperrt.

**Out-of-Scope:** Eigener PDP oder zweiter Regelinterpreter neben dem BLF.

---

### LH-FA-10 — Durchsetzbare verpflichtende Auflagen

**Beschreibung:** Die Anwendung unterscheidet Bedingungen vor Zugriffseröffnung, fortlaufende Bedingungen,
nachgelagerte Nachweise und Schutzmaßnahmen bei Sicherheitsereignissen. Beispiele sind aktuelle MFA-Assurance,
verifizierter Systemzustand, begrenzte Netzverbindung, Sitzungsbegrenzung und gegebenenfalls Sitzungsaufzeichnung.
Erforderliche Auflagen werden vor einer Zugriffseröffnung gegen die nachgewiesenen Fähigkeiten der konkreten PEPs
und Zielsysteme geprüft. Eine bedingte Entscheidung ist bis zur Erfüllung sämtlicher Vorbedingungen keine
ausführbare Erlaubnis.

Fortlaufende Bedingungen müssen entsprechend dem Profil überwacht und bei Wegfall wirksam eingeschränkt oder beendet
werden. Fehlende oder widersprüchliche Nachweise dürfen nicht durch einen weniger sicheren Zugriff ersetzt werden.
Nachgelagerte Pflichten verbleiben bis zur verifizierten Erfüllung offen; ihr Scheitern wird als Verletzung erfasst.

Der genehmigte absolute Endzeitpunkt des PAM-Grants beziehungsweise die früheste einschlägige absolute
Grenze gilt für alle im Profil zugesicherten nutzbaren Wirkungen, einschließlich ausgegebener Credentials,
abgeleiteter Tokens, Sitzungen und fortdauernder Verbindungen. Gemäß PAM LH-FA-04 begründet eine relative
TTL ab Ausgabe oder verspäteter Bereitstellung keine Verlängerung. Die technische Hard-Expiry-Garantie wird
getrennt von der Frist für vorzeitigen Widerruf nachgewiesen und muss auch bei Ausfall der normalen
Steuerung und Invalidierungsverbindung eingehalten werden. Der konkrete PEP- und Zielumfang sowie
berücksichtigte Uhrabweichungen werden dokumentiert. Nicht lokal oder unabhängig durchsetzbare Grenzen
werden nicht als nachgewiesen ausgegeben.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: eine genehmigte Sitzung verlangt MFA und technisch erzwungenen Ablauf. Wenn: beides
  nachgewiesen wird. Dann: die Sitzung darf im bestätigten Umfang eröffnet werden.
- **Boundary:** Gegeben: eine Policy verlangt Aufzeichnung für die gesamte laufende Sitzung. Wenn: die Aufzeichnung
  ausfällt. Dann: die nach Profil geforderte Einschränkung oder Beendigung wird eingeleitet und ihre Wirkung verfolgt.
- **Negative:** Gegeben: ein Ziel kann eine zwingende Zeitbegrenzung oder eine andere Pflichtauflage nicht
  nachweislich erzwingen. Wenn: Freigabe geprüft wird. Dann: keine Eröffnung, keine stillschweigende Abschwächung.

- **Zusätzlicher Prüffall:** Ein Grant endet absolut zu T. Das Credential wird unmittelbar vor T ausgegeben
  beziehungsweise die Sitzung eröffnet; anschließend fallen Runtime, PDP und Invalidierungsverbindung aus.
  Keine weitere im Profil zugesicherte Nutzung ab T, auch nicht mit aus dem Credential abgeleitetem Token.
  Eine erst nach T wirksam werdende Operation begründet keine Erlaubnis; ihre mögliche Exposition bleibt
  sichtbar.

**Out-of-Scope:** Eigenes MFA-Verfahren oder eigene Speicherung von Sitzungsaufzeichnungen.

---

### LH-FA-11 — Domänenübergreifende Zugriffskoordination (Policy Administrator)

**Beschreibung:** Die Referenzanwendung koordiniert für jeden konkreten Zugriff die vom fachlichen Modell geforderten
Teilfreigaben, Vorbedingungen, technischen Wirkungen und validierten Nachweise. Sie weist die Rolle des Policy
Administrators für jeden Zugriffspfad einer konkreten Komponente oder einer koordinierten Komposition zu.
Der Policy Administrator steuert die Eröffnung, Einschränkung und Beendigung des Zugriffspfads. Er ersetzt weder
die fachlichen Freigaben noch den PDP oder den PEP.

Ein Zugriff ist erst bereit, wenn alle benötigten Teilvoraussetzungen aktuell und verifiziert sind. Änderungen
während der Vorbereitung werden vor der Eröffnung berücksichtigt; erkennbar überholte Erlaubnisse werden nicht
verwendet. Erforderliche Reihenfolge und Abhängigkeiten sind fachlich nachvollziehbar. Teilweise Bereitstellung,
Wirkung unbekannt, bereit, eröffnet, fortdauernd, invalidiert, Entzug ausstehend und verifiziert beendet sind
unterscheidbar. Soweit Teilmaßnahmen schon technische Wirkung besitzen, wird deren verbleibende Exposition
auch bei fehlender Gesamtfreigabe erfasst.

Die Komposition verspricht keine verteilte Atomarität. Fehlerhafte oder abgebrochene Vorgänge können nur durch
fachlich autorisierte und technisch sichere Schutz- oder Kompensationsmaßnahmen aufgelöst werden. Ein nicht
sicherer Teilzustand löst die vereinbarte Sperre und Eskalation aus.

Der Gesamtstatus bereit ist aus den aktuellen, zur selben Zugriffsgeneration passenden Teilzuständen
abzuleiten. Nach PAM LH-FA-19 ist die Bereitmeldung auch nach zuvor verifiziertem Erfolg zurückzunehmen,
sobald eine erforderliche NET- oder andere Teilvoraussetzung wegfällt. Eine nachfolgende Eröffnung ist
gesperrt; bei bereits laufendem Zugriff greift LH-FA-14. Verspätete Erfolgsmeldungen alter Generationen oder
bloße Wiedererreichbarkeit begründen keine erneute Bereitmeldung. Fachliche Grant-Zustände bleiben bei der
zuständigen Fachdomäne.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: eine Wartung benötigt IAM-Berechtigung, NET-Kommunikation und PAM-Grant. Wenn: die
  Voraussetzungen koordiniert, umgesetzt und verifiziert werden. Dann: die Zugriffseröffnung erfolgt erst bei
  vollständigem aktuellem Nachweis und wird korreliert dokumentiert.
- **Boundary:** Gegeben: das IAM-Recht ist eingerichtet, der NET-Abgleich noch offen. Wenn: eine Eröffnung
  versucht wird. Dann: kein Status bereit; Teilwirkung ist sichtbar und das fachlich vorgesehene Verfahren greift.
- **Negative:** Gegeben: die PAM-Freigabe wird zwischen bestätigten Teilmaßnahmen und Zugriffseröffnung entzogen.
  Wenn: der Vorgang fortgesetzt wird. Dann: keine Eröffnung auf Basis des alten Stands; bereits bewirkte Rechte
  werden nach dem autorisierten Schutzverfahren behandelt.

- **Zusätzlicher Prüffall:** Ein Zugriff ist bereits bereit, aber nicht eröffnet. Die notwendige
  NET-Freigabe entfällt, anschließend trifft eine alte positive Bestätigung ein. Die Bereitmeldung bleibt
  zurückgenommen und eine Eröffnung wird verweigert. Variante bei bereits eröffnetem Zugriff: Schutzmaßnahme
  und tatsächliche Wirkung werden verfolgt.

**Out-of-Scope:** Ein allgemeiner Workflow-Server oder die Zusage einer domänenübergreifenden ACID-Transaktion.

---

### LH-FA-12 — Verifizierte Sollzustandsprovisionierung

**Beschreibung:** Dauerhafte externe Zieländerungen werden über den generischen BLF-Provisionierungsvertrag
und die fachlich zuständigen Frameworks abgewickelt. Je Zielressource werden Verwaltungsumfang, Eigentum,
fachliche Bedarfe, aktuelle Sollversion, technische Ausführungsberechtigung und Nachweis der Zielfähigkeit
berücksichtigt. Die Komposition meldet keine vom Ziel allein quittierte Schreiboperation als erfolgreiche
Provisionierung. Sollentscheidung, Auftragsverarbeitung, Schreibbestätigung, verifizierter Konfigurationszustand
und tatsächliche Zugriffswirkung werden getrennt geführt.

Die allgemeinen Regeln für Konkurrenz, Wiederholung, Fremdbestand, geteilte Bedarfe und unbekannte
Wirkung stammen aus [BLF-PROV][cr-prov] und den NET-/PAM-Fachverträgen. Die Referenz weist deren
Zusammenspiel durch reale Zielproben nach. Interaktive Sitzungseröffnung und -beendigung werden
dabei nicht als idempotente Sollzustandsänderungen angenommen.

Gemäß PAM LH-FA-06–08/10/12/14 werden Credential-Ausgabe, Rotation, Lease und beobachtete Sitzung von
dauerhaften Sollzuständen unterschieden. Fehlende Lease oder beendete Sitzung sind kein Auftrag zur
automatischen Neuausgabe beziehungsweise Wiedereröffnung, auch nicht nach Drift, Neustart oder Restore.
Unbekannte Wirkung der Ausgabe oder Rotation ist nach dem autorisierten Fachverfahren zu klären; eine neue
Credential-Generation allein beweist weder Widerruf der alten noch die Ungültigkeit abgeleiteter
Credentials. Reguläre Rotation bleibt gegenüber Trust-Anchor-Rotation und Notfall-Credential-Wechsel
unterscheidbar. Nicht demonstrierte Rotationsfähigkeiten sind im Profil als nicht nachgewiesen ausgewiesen.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: ein genehmigter Sollzustand. Wenn: die Zieländerung geschrieben und verifiziert wird.
  Dann: der Auftrag weist Entscheidung, Sollversion, Ziel und Verifikation nachvollziehbar aus.
- **Boundary:** Gegeben: die Schreiboperation wirkt, ihre Antwort geht verloren und ein neuer Sollstand trifft ein.
  Wenn: die Verarbeitung wieder aufgenommen wird. Dann: keine unsichere Wiederholung; bei unbekannter Wirkung
  bleibt der betroffene Schreibbereich gemäß BLF-Vertrag gesperrt, die Exposition sichtbar.
- **Negative:** Gegeben: eine veraltete Freigabe, nicht nachgewiesene Zieloperation, Fremdbestand ohne zulässige
  Übernahme oder nicht autorisierte Zielbindung. Wenn: ein Schreibauftrag verarbeitet wird. Dann: keine
  unzulässige Zieländerung.

- **Zusätzlicher Prüffall:** Nach wirksamer Credential-Ausgabe geht die Antwort verloren; anschließend fehlt
  die Lease im Inventar und eine Sitzung ist beendet. Wiederanlauf und Restore lösen nicht allein wegen
  Drift eine erneute Ausgabe oder Sitzungseröffnung aus. Bei behaupteter regulärer Rotation zusätzlich
  nachweisen, dass eine unbestätigte alte Credential-Wirkung als Restexposition geführt wird.

**Out-of-Scope:** Neue generische Provisionierungsengine, allgemeines IaC oder beliebige Infrastrukturänderungen.

---

### LH-FA-13 — Externe Enforcement Points und tatsächliche Zugriffswirkung

**Beschreibung:** Die Referenzanwendung bindet externe PEPs über veröffentlichte Verträge an. Ein PEP wird authentisiert
und für einen bestimmten Mandanten, Zugriffspfad und Verwaltungsbereich autorisiert. Eine ausführbare Entscheidung
ist entsprechend dem Vertrag gegen Manipulation, Verwechslung und unzulässige Wiederverwendung geschützt.
Der PEP prüft Gültigkeit, Bindung und den erforderlichen autoritativen Invalidierungsstand vor Zugriffseröffnung.
Fortdauernde Freigaben besitzen nachweislich erzwungene zeitliche und sachliche Grenzen.

Für jede beanspruchte Zugriffsart ist nachzuweisen, dass ein erlaubter Zugriff funktioniert und unzulässige,
abgelaufene oder entzogene Zugriffe tatsächlich verweigert beziehungsweise beendet werden. Eine erfolgreiche
API-Antwort, ein korrekter Readback oder eine vom Ziel selbst gemeldete Sperre belegt nicht allein diese Wirkung.
Soweit nach Sicherheitsprofil erforderlich, wird die Wirkung durch eine vom steuernden Aufruf getrennte Beobachtung
oder tatsächliche Zugriffsprobe festgestellt. Verfügbarkeit oder Fehler eines Prüfdienstes allein gelten nicht als
Zugriffssperre. Kontrollproben weisen nach, dass weiterhin zulässige Zugriffe grundsätzlich funktionieren.

Ein direkt im Ziel autorisierter Alternativpfad gehört zur Schutzprüfung, soweit er den beanspruchten Zugriff
umgehen kann. Nicht nachgewiesene Fähigkeiten werden nicht als vorhanden ausgegeben. Ein PEP mit unklarer
Vertrauenswürdigkeit darf sich nicht selbst einen unabhängigen Wirksamkeitsnachweis ausstellen.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: ein autorisierter PEP und eine gültige Entscheidung für eine konkrete Zugriffsaktion.
  Wenn: der Zugriff erfolgt. Dann: eine tatsächliche erlaubte Probe gelingt und wird mit der Entscheidung korreliert.
- **Boundary:** Gegeben: eine Ziel-API bestätigt den Entzug, eine bestehende Sitzung kann aber weiter fachlich
  zulässige Testoperationen ausführen. Wenn: die Wirkung geprüft wird. Dann: kein Status verifiziert beendet;
  verbleibende Exposition wird erfasst und eskaliert.
- **Negative:** Gegeben: eine alte oder für eine andere Ressource ausgegebene Entscheidung, ein fremder PEP oder
  eine Umgehung des vorgesehenen Zugriffspfads. Wenn: der Zugriff versucht wird. Dann: der ungeeignete Nachweis
  wird abgewiesen; eine tatsächlich mögliche Umgehung lässt das betroffene Schutzprofil scheitern.

**Out-of-Scope:** Eigenes universelles Gateway, eigene Firewall oder ein eigener SSH-/RDP-Session-Proxy.

---

### LH-FA-14 — Laufende Neubewertung und kontrollierter Entzug

**Beschreibung:** Die Komposition führt die für fortdauernde Zugriffe relevanten abhängigen Entscheidungen,
Policy- und Trust-Stände, Zuständigkeiten und externen Wirkungen nachvollziehbar zusammen. Änderungen an
Berechtigungen, Zielbindungen, Identität, Policy, Trust oder Pflichtauflagen lösen die erforderliche Invalidierung
und Neubewertung nach BLF-Vertrag aus. Auch neue Verbote, die in der ursprünglichen Begründung nicht vorkamen,
werden berücksichtigt. Eine Verlängerung verlangt eine neue vollständige Entscheidung.

Ereignisse werden dauerhaft und wiederaufnehmbar verarbeitet. Duplikate, Reihenfolgewechsel, verspätete
Bestätigungen, verlorene Ereignisse und Neustarts dürfen keine ältere Erlaubnis reaktivieren. Fristbasierte
Prüfung ergänzt die ereignisgesteuerte Invalidierung. Bei Verlust erforderlichen Vertrauens werden keine neuen
betroffenen Freigaben erteilt. Für fortdauernde Zugriffe gelten die nachweislich technisch begrenzten Fristen
des jeweiligen PEP- und Zielprofils.

Entzugsmaßnahmen werden entsprechend ihrer fachlichen Zuständigkeit ausgeführt: IAM-Sperre, Entfernung konkreter
Berechtigungen, Entzug von Credentials, Sitzungseinschränkung oder -beendigung, NET-Sperre und weitere ausdrücklich
autorisierte Schutzmaßnahmen. Der Entzug eines Grants ersetzt nicht die Prüfung laufender Sitzungen, fortbestehender
Credentials oder Netzwerkverbindungen. Eine bestehende TLS-Verbindung gilt nicht durch Zertifikatswiderruf allein
als beendet.

Die native IAM-Mandantensperre nach LH-FA-37 b) hält Aufgaben und zeitgesteuerte Übergänge einschließlich
IAM-Entzügen an. Die Referenz übersteuert diese Sperre nicht und weist ausstehende native Entzüge weiterhin
als offen aus. Das Profil muss für den geschützten Zugriff unabhängig davon autorisierte, technisch wirksame
Schutzpfade über PEPs beziehungsweise gemäß NET-/PAM-Vertrag oder lokal erzwungene Gültigkeitsgrenzen
nachweisen. Diese dürfen keine fachlichen Rechte erweitern oder technische Schutzsperren umgehen. Ein nicht
nachweisbarer Schutz bei ruhendem IAM-Auftrag blockiert die entsprechende Profilgarantie. Entzug nach
Mandantenentsperrung erfolgt nur gemäß dem dann gültigen autorisierten Fachvertrag. Eine bekannt veraltete
sicherheitsrelevante Grundlage (LH-FA-09) ist kein gültiger Nachweis für eine Verlängerung; die tatsächliche
Wirkung der Schutzpfade bleibt separat nachzuweisen.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: ein eröffneter, zulässiger Zugriff. Wenn: der Trust-Nachweis autorisiert widerrufen wird.
  Dann: die Entscheidung wird invalidiert, alle erforderlichen Entzugsmaßnahmen werden koordiniert und ihre
  tatsächliche Wirkung wird für alle betroffenen Pfade geprüft.
- **Boundary:** Gegeben: ein Invalidierungsereignis geht verloren und eine ältere Erlaubnis trifft verspätet ein.
  Wenn: der Zugriff fortdauert. Dann: keine Reaktivierung einer bekannten Sperre; spätestens die vertraglich
  erzwungene Gültigkeitsgrenze beendet die Fortsetzung oder weist eine unzureichende Garantie nach.
- **Negative:** Gegeben: die IAM-Rolle wurde erfolgreich entfernt, Credential oder Sitzung bleiben verwendbar.
  Wenn: der Entzug zusammengefasst wird. Dann: kein vollständiger Entzug, offene Teilwirkung wird eskaliert.

- **Zusätzlicher Prüffall:** Ein IAM-Mandant ist gesperrt und ein laufender geschützter Zugriff verliert
  erforderliches Vertrauen. Der IAM-Entzug bleibt während der Sperre offen; keine neue Freigabe. Der
  unabhängige Schutzpfad beziehungsweise die nachgewiesene lokale Ablaufgrenze verhindert weitere Nutzung
  innerhalb der vereinbarten Grenze. Kein fälschlich vollständig gemeldeter IAM-Entzug.

**Out-of-Scope:** Globale sofortige Entzugsgarantie, Rückholung bereits kopierter Secrets oder ausgelieferter Daten.

---

### LH-FA-15 — Exposition, Incident-Koordination und Wiederzulassung

**Beschreibung:** Die Referenzanwendung stellt den aktuellen Gesamtzustand eines Zugriffs und die bestätigten,
unbekannten oder weiterhin möglichen Einzelwirkungen dar. Mindestens fachlicher Auslöser, Zeitpunkt seiner
Kenntnisnahme, Invalidierung, angeforderte Maßnahmen, technische Bestätigungen, verifizierte Sperrzeitpunkte und
verbleibende Exposition sind korrelierbar. Der Nichtnachweis einer Sperre wird nicht als positiver Nachweis einer
fortbestehenden Erlaubnis behandelt; beides bleibt unterscheidbar.

Unbekannte Wirkung, überschrittene Sicherheitsfrist, nicht erreichbarer PEP, nicht beendete Sitzung, fehlende
Zielverifikation oder Drift mit sicherheitsrelevanter Auswirkung werden an autorisierte Betriebs- und
Incident-Verantwortliche eskaliert. Bei unbewiesener Sicherheitsgrenze bleiben neue betroffene Zugriffe gesperrt.
Notfallentzüge dürfen entsprechend den ausdrücklich dafür vorgesehenen Verträgen ohne gewöhnliche Zugriffsfreigabe
wirken, dürfen dabei aber keine Rechte erweitern oder technische Schutzsperren umgehen.

Wiederzulassung nach Kompromittierung verlangt die autorisierte Entscheidung des zuständigen Verantwortlichen,
frische gültige Nachweise, die Klärung offener Sicherheitswirkungen und eine neue Zugriffsentscheidung. Ein
wieder erreichbares System oder eine manuelle Erfolgsmeldung allein genügt nicht.

Unabhängige Schutzoperationen gemäß LH-FA-07/14/17 bleiben separat autorisiert und auch bei Ausfall der
gewöhnlichen Policy-Entscheidung erreichbar, soweit diese Verfügbarkeit zum beanspruchten Profil gehört.
Schutzoperationen haben keinen allgemein freigebenden Ersatzpfad. Die technische Sperre eines konkreten
Pfads und noch offene fachliche Entzüge werden getrennt dargestellt.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: ein gemeldeter kompromittierter Principal. Wenn: der Incident-Fall verarbeitet wird.
  Dann: Sperre, betroffene Zugriffe, einzelne Entzugswirkungen und deren Nachweise sind einem Fall zugeordnet.
- **Boundary:** Gegeben: ein PEP ist nach einem Entzug nicht erreichbar, ein anderer bestätigt wirksame Sperre.
  Wenn: der Betriebsstatus ausgewertet wird. Dann: beide Teilstände bleiben unterscheidbar; der ungeklärte Pfad
  wird als verbleibende Exposition behandelt.
- **Negative:** Gegeben: ein Betreiber markiert einen nicht verifizierten Entzug manuell als erledigt oder eine
  ehemals kompromittierte Quelle meldet sich lediglich wieder erreichbar. Wenn: neuer Zugriff verlangt wird.
  Dann: keine automatische Wiederzulassung; die fehlende Evidenz bleibt sichtbar.

**Out-of-Scope:** Eigene Security-Analytics- oder Incident-Management-Plattform und behördliche Vorfallmeldung.

---

### LH-FA-16 — Bestandsabgleich, Drift und konkurrierende Verwaltung

**Beschreibung:** Die Anwendung nutzt die jeweiligen Inventar- und Drift-Funktionen der Fachdomänen und korreliert
deren Ergebnisse mit dem beanspruchten Zugriffsschutz. Manuelle Zieländerungen, indirekte oder unerwartet
zusammengesetzte Rechte, geänderte Netzwerkpfade, fremdverwaltete Ressourcen sowie verlorene Adapter- oder
PEP-Voraussetzungen werden im vereinbarten Prüfbereich erkannt und bewertet.

Fehlende Einsicht ist keine bewiesene Abwesenheit. Unvollständige oder konkurrierende Verwaltung darf keine
unautorisierte Änderung auslösen. Eine automatisch ausführbare Korrektur oder Einschränkung verlangt gültige
fachliche Autorisierung und nachgewiesene technische Sicherheit. Andere Fälle führen zu Sperre betroffener
Freigaben, Ausweisung von Drift oder Exposition und Eskalation. Die Korrektur einer Konfiguration wird zusätzlich
durch tatsächliche Zugriffswirkung geprüft, soweit dies zum beanspruchten Schutzprofil gehört.

Ein fehlender PAM-Credential-Lease-Eintrag oder eine beobachtete beendete Sitzung löst keinen automatischen
erneuten Ausgabe- oder Eröffnungsvorgang aus (LH-FA-12).

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: eine manuell abweichende verwaltete Netzwerkregel. Wenn: der vereinbarte Abgleich erfolgt.
  Dann: Drift wird erkannt und nach autorisierter Vorgabe behandelt und verifiziert.
- **Boundary:** Gegeben: ein gemeinsames Zielobjekt mit fremdverwalteten Attributen oder überlappenden Bedarfen.
  Wenn: ein fachlicher Bedarf entfällt. Dann: keine Änderung außerhalb der nachgewiesenen Verwaltungsgrenze.
- **Negative:** Gegeben: das Inventar ist unvollständig oder ein nicht verwalteter Zugriffsweg ermöglicht die
  eigentlich untersagte Aktion. Wenn: das Profil verifiziert wird. Dann: keine unzulässige Bereinigung und keine
  Erfolgsmeldung vollständiger Isolation.

**Out-of-Scope:** Globaler Abgleich unbekannter unabhängiger Installationen oder unkontrollierte Fremdbestandsübernahme.

---

### LH-FA-17 — Wiederanlauf und Schutz vor Wiederaufleben entzogener Rechte

**Beschreibung:** Fachdomänen und BLF werden gemäß ihren gemeinsamen Restore-Verträgen wiederhergestellt.
Die Referenzanwendung führt keinen alten Datenbestand als alleinige Autorität für aktuell gültige Vertrauens-,
Policy-, Sperr- und Freigabestände. Der für ihre Freigaben erforderliche aktuelle autoritative Stand sowie die
nach Vertrag erforderlichen Entscheidungsgenerationen liegen außerhalb des gemeinsam zurückgesetzten Zustands.
Die Recovery-Reihenfolge und die Voraussetzungen der Wiederzulassung sind dokumentiert und überprüfbar.

Neustart ohne Restore, Wiederanlauf nach Restore und Wiederzulassung nach Kompromittierung bleiben unterscheidbar.
Bis aktuelle Freigabestände, Vertrauensanker und Sperren sowie der Schutz gegen ältere Entscheidungsgenerationen
nachgewiesen sind, werden keine neuen möglicherweise veralteten Freigaben wirksam. Nicht geklärte laufende
externe Zugriffe, unbekannte Zieloperationen und offene Entzüge werden aus den maßgeblichen Ständen rekonstruiert
beziehungsweise erneut ermittelt. Es gibt keine automatische Annahme eines externen Entzugs nach Restore.

Das Integrationsprofil realisiert den Nachweis der Kontrolle IDA-16 und des gemeinsamen Abnahmeprofils von
ida-compliance, ohne die native IAM-Restore-Semantik umzudefinieren: Wiederhergestellte Principal-
Zuordnungen können dem Sicherungsstand entsprechen (IAM LH-FA-24); Sicherheitssperren innerhalb des
Verlustfensters können fehlen (LH-FA-32), frühere signierte Regelpakete können wieder vorliegen (LH-FA-14),
und ausstehende Aufträge können bei Initialisierung erneut anlaufen (LH-FA-02/09). Die bestehende externe
Ablage allein ist kein vollständiges synchrones Journal aller hierfür benötigten aktuellen Zustände.

Vor Wiederaufnahme betroffener erlaubender Worker-Schreibvorgänge und bevor ein PEP betroffene Zugriffe
wieder eröffnen kann, muss eine vom wiederhergestellten Zustand unabhängige Wiederanlaufsperre wirksam sein.
Sie erfasst auch erlaubende asynchrone Aufträge, nicht nur den öffentlichen Zugriffseinstieg. Bereits
laufende geschützte Wirkungen sind begrenzt beziehungsweise durch unabhängige Schutzmaßnahmen abzusichern.
Freigabe der Sperre erst nach autorisiertem Reconcile mit nicht zurückgesetzten aktuell maßgeblichen Trust-,
Policy-, Principal-Zuordnungs-, Sperr- und Freigabeinformationen sowie Auftragsgenerationen. Der Nachweis
muss das Verlustfenster der Sicherung abdecken. Unvollständige oder unerreichbare autoritative Stände lassen
den betroffenen Bereich gesperrt. Keine Korrektur mittels direkter Änderung der Fachpersistenz; notwendige
Wiederaufnahme-/Sperrfähigkeiten der öffentlichen Verträge sind vor realer Abnahme nachzuweisen. Andernfalls
bleibt das Profil blockiert.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: eine identifizierte Sicherung und erreichbare unabhängige autoritative Stände. Wenn:
  ein Restore und die vorgesehene Recovery erfolgen. Dann: erwartete Daten sind lesbar, notwendige Funktionen
  nutzbar und neue zulässige Zugriffe setzen aktuelle Nachweise voraus.
- **Boundary:** Gegeben: eine Sicherung vor einem inzwischen wirksamen Entzug. Wenn: sie zurückgespielt und
  eine alte Freigabe oder verspätete Bestätigung erneut angeboten wird. Dann: der entzogene Zugriff lebt nicht
  wieder auf; die Sperre wird am realen Ziel durch eine Zugriffsprobe und eine berechtigte Kontrollprobe belegt.
- **Negative:** Gegeben: der externe aktuelle Trust- oder Sperrstand ist nach Restore unerreichbar oder alt.
  Wenn: ein neuer betroffener Zugriff angefordert wird. Dann: keine Freigabe; offene Entzüge und Ungewissheit
  bleiben sichtbar bis zur sicheren Wiederaufnahme.

- **Zusätzlicher Prüffall:** Eine Sicherung liegt vor einer Principal-Neuzuordnung, einer
  IAM-Sicherheitssperre und Policy- Aktivierung. Nach Restore werden alter Principal, altes signiertes
  Regelpaket und ein alter erlaubender Worker-Auftrag angeboten. Die unabhängige Sperre verhindert alte
  erlaubende Schreibwirkung und Zugriffseröffnung bereits beim Start. Erst nach autorisiertem Abgleich und
  verifizierten aktuellen Ständen ist eine frische zulässige Kontrollfreigabe möglich. Variante: Verlust im
  Sicherungsfenster oder nicht erreichbarer autoritativer Stand; keine Wiederzulassung.

**Out-of-Scope:** Universelle Wiederherstellung sämtlicher externer Systeme oder ohne Profil garantierte RTO/RPO.

---

### LH-FA-18 — Kontrollierter Notfallzugriff

**Beschreibung:** Die Anwendung weist das Zusammenspiel des Open-PAM-Notfallzugriffs mit IAM, NET, Trust und
externen Enforcement-Systemen nach. Notfallpfade sind vorab fachlich autorisiert, sachlich und zeitlich begrenzt,
individuell zurechenbar und getrennt vom gewöhnlichen Freigabepfad abgesichert. Ein Ausfall des gewöhnlichen
PDP, IdP oder Genehmigungssystems erzeugt keine allgemeine Ersatzberechtigung. Welche unabhängigen Nachweise bei
welchem Ausfall noch gefordert werden, ist im Notfallprofil ausdrücklich festgelegt.

Notfallnutzung wird mit einem geeigneten unabhängigen Audit- oder Ersatz-Audit-Pfad erfasst. Nach der Nutzung
folgen nach dem fachlich vereinbarten Verfahren Überprüfung, Entzug, gegebenenfalls Credential-Rotation und
Wiederbereitschaft. Kann eine zwingende Schutzauflage nicht erfüllt werden, darf der Notfallzugriff nicht
unter einem unbewiesenen Schutzversprechen freigegeben werden. Unbekannte Entzugswirkung wird wie beim normalen
Zugriff behandelt.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: gewöhnliche Freigabe ist ausgefallen und ein vorab genehmigter Notfallpfad ist
  verfügbar. Wenn: ein autorisierter Notfallberechtigter ihn nutzt. Dann: nur die festgelegte begrenzte Handlung
  gelingt; Nutzung und unabhängige Nachprüfung sind nachvollziehbar.
- **Boundary:** Gegeben: die genehmigte Notfalldauer endet. Wenn: danach erneut Zugriff versucht wird. Dann:
  die nachgewiesene Ablaufgrenze greift; erforderlicher Entzug und Rotation werden verfolgt.
- **Negative:** Gegeben: ein nicht freigegebener Benutzer verwendet den normalen Systemausfall als Begründung für
  einen Notfallzugriff. Wenn: er Zugriff beantragt. Dann: keine Rechteausweitung und auditierbare Abweisung.

**Out-of-Scope:** Generelle Verfügbarkeit privilegierten Zugriffs bei beliebigem vollständigem Infrastrukturausfall.

---

### LH-FA-19 — Kubernetes-Integrationsprofil einschließlich Control Plane

**Beschreibung:** REF-CORE verwendet mindestens einen realen, vom Referenzaufbau administrierbaren Kubernetes-Cluster
als Ziel. Das Profil unterscheidet fachliche Konten und Workload-Identitäten, verwaltete RBAC-Bindungen,
Netzwerkzugriff, kurzlebige privilegierte Zugriffsmöglichkeiten und laufende Zugriffe. Es weist mindestens einen
verwalteten privilegierten API-Zugriff und einen gesteuerten Dienst-zu-Dienst-Zugriff nach.

Die im IAM-Zielvertrag zugelassenen Kubernetes-RBAC-Operationen bleiben unverändert. Insbesondere begründet dieses
Lastenheft keine Erlaubnis zur Anlage oder Änderung beliebiger Rollen, System-Bindings oder systeminterner Principals.
Bestehende Rollen werden nur im erlaubten Verwaltungsumfang zugewiesen. Netzwerk- oder Laufzeit-Enforcement
für die jeweiligen Pfade wird durch geeignete externe Komponenten umgesetzt.

Ein Control-Plane-Teilprofil erfasst die tatsächlichen Kommunikations- und Vertrauensbeziehungen von API-Server,
Controller Manager, Scheduler, etcd und Kubelet für den gewählten Clusteraufbau. Es unterscheidet identitätsbasierte
API- und administrative Zugriffe, Netzwerkreichweite sowie die Berechtigungen systeminterner Komponenten.
Mindestens ein realer geschützter administrativer API-Pfad und ein separat durchgesetzter Infrastruktur-
Netzwerkpfad im Control-Plane-Umfeld werden geprüft. Die Abnahme umfasst erlaubte Kommunikation für den ordnungsgemäßen
Betrieb und verweigerte Kommunikation außerhalb des verwalteten Schutzprofils.

Direkte etcd- und Kubelet-Zugriffe und weitere Bypass-Pfade werden in den Schutzumfang oder die dokumentierten
Restrisiken aufgenommen. Für einen beanspruchten geschützten Pfad muss der Bypass-Negativtest bestehen.
Nicht vom Integrator prüfbare Provider- oder Systempfade werden als solche ausgewiesen. Eine standardmäßige
Kubernetes NetworkPolicy für Pods allein gilt nicht als Nachweis der Isolierung aller Control-Plane- oder
Host-Verbindungen. Ein kompromittierter
API-Server oder etcd gilt außerhalb nachgewiesener unabhängiger Kontrollen weiterhin als kritische Vertrauensgrenze.

Der IAM-Kubernetes-Zielvertrag (IAM LH-FA-05/30 und Betriebsleitfaden) verwaltet Bindungen an bestehende
Rollen und schließt reservierte Benutzer-/Gruppennamen mit Präfix `system:` aus. Native interne
Systemidentitäten und Komponentenrechte sind nicht allein dadurch governance-fähig. Die fachliche
Rollenauswahl begrenzt eine kompromittierte technische Connector-Identität nicht über ihre tatsächlichen
RBAC-Rechte hinaus. Der Connector kann im technisch zugelassenen Bereich möglicherweise selbst erlaubte
bestehende Rollen binden und fremde Bindungen einschließlich System-Bindings verändern; fachliche
Verwaltungsgrenzen werden daher nicht als unabhängige technische Isolation gewertet. Gleichnamige neu
angelegte ServiceAccounts können vorhandene Bindungen erneut nutzen. Die Referenz belegt aktuelle
Objektbindung und tatsächliche Zielwirkung; alte Freigaben gelten nicht als Nachweis neuer Identität. Nicht
verhinderbare Wirkung ist einschließlich des Schadensradius ausdrücklich auszuweisen.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: eine genehmigte zeitlich begrenzte administrative Berechtigung und bestätigte NET- und
  PAM-Voraussetzungen. Wenn: die im Test freigegebene Kubernetes-API-Operation ausgeführt wird. Dann: erlaubte
  Operation gelingt, andere Operationen außerhalb des geforderten Umfangs werden verweigert.
- **Boundary:** Gegeben: eine laufende, vom Profil erfasste API-Sitzung oder ein lang laufender Zugriff. Wenn:
  der zugehörige Grant entzogen wird. Dann: tatsächliche weitere Zugriffsmöglichkeit und gegebenenfalls bestehende
  Verbindung werden getrennt gemessen; eine nur entfernte RoleBinding wird nicht als sicherer Sitzungsentzug
  ausgegeben.
- **Negative:** Gegeben: nicht autorisierte Identität oder ein vom Kontrollumfang erfasster Alternativpfad zu
  API-Server, Kubelet oder etcd. Wenn: der betreffende Zugriff kontrolliert in der Testumgebung versucht wird.
  Dann: verweigert das beanspruchte Profil den Zugriff; ein unerwartet erfolgreicher Zugriff lässt die betroffene
  Garantie scheitern.
- **Boundary (Systembetrieb):** Gegeben: die definierten Control-Plane-Netzwerkbeschränkungen sind aktiv. Wenn:
  die benötigten Systemkommunikationen und ein unzulässiger Testpfad überprüft werden. Dann: die erlaubten
  Systemfunktionen bleiben funktionsfähig, der untersagte Pfad ist nachweislich gesperrt.

- **Zusätzlicher Prüffall:** Im autorisierten isolierten Labor werden effektive Connector-Rechte und
  Rollenumfang sowie fremde Bindings innerhalb und außerhalb der tatsächlich zugesagten Grenze geprüft. Eine
  fachliche Positivliste oder ein separates Credential allein belegt keine technische Isolation. Eine
  unabhängig geschützte zweite Zielbindung und Grenzen innerhalb desselben Clusters werden getrennt
  bewertet.
- **Zusätzlicher Prüffall:** Ein ServiceAccount wird kontrolliert entfernt und gleichnamig neu angelegt.
  Eine alte Freigabe darf nicht als aktuelle Identitätsbindung gelten; unerwartet wirksame alte
  RBAC-Bindungen sind Restexposition oder führen zum Scheitern der beanspruchten Schutzgarantie.

**Out-of-Scope:** Vollständige Neugestaltung der Kubernetes-Control-Plane, etcd-Autorisierungsersatz und Zusage
einer gegen beliebige bösartige Control-Plane-Komponenten resistenten Clusterarchitektur.

---

### LH-FA-20 — Linux- und privilegiertes Systemzugriffsprofil

**Beschreibung:** REF-CORE weist einen realen administrativen Zugriff auf ein vom Test kontrolliertes Linux-Ziel
nach. Identität, Zielkonto, zugelassene privilegierte Operationen, Netzwerkverbindung, Credential-Gültigkeit
und fortdauernde administrative Sitzung werden über die gemeinsame Governance korreliert. Der Test verwendet
tatsächlich wirksame externe Identitäts-, Privilegien- und Sitzungsmechanismen. Ein PAM-Grant darf nicht allein
aufgrund der Ausstellung eines Credentials als durchgesetzt gelten.

Die Testumgebung weist mindestens einen erlaubten privilegierten Vorgang, eine verweigerte Operation außerhalb
des Umfangs, Ablauf oder Widerruf des Credentials im zugesicherten Profil sowie die wirksame Einschränkung oder
Beendigung der erfassten Sitzung nach. Alternative direkte Anmeldung, gemeinsam verwendete Konten, fortbestehende
privilegierte Prozesse oder zwischengespeicherte Rechte werden berücksichtigt, soweit sie die beanspruchte
Zugriffsgrenze umgehen können. Unbegrenzt gewährte Root-Rechte oder bösartiger Zielkernel werden nicht als
beherrscht vorausgesetzt.

Wird Open IAM FreeIPA als Zieladapter eingebunden, gelten dessen Zielvertrag und Ausschlüsse: verwaltete
Konten, HBAC- und Sudo-Konfiguration belegen nicht die sofortige Beendigung bestehender Sitzungen;
Keytab-/Passwortausgabe, Schlüsselrotation und Host-Enrolment gehören nicht zu seiner zugesagten Funktion.
Für die im Linux-Profil verlangte Credential- und Sitzungswirkung werden geeignete separate externe
Enforcement-Komponenten benötigt. Die Capability-Matrix weist diese Zuständigkeit aus.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: ein gültiger und sachlich begrenzter Wartungsgrant. Wenn: die freigegebene Systemaktion
  versucht wird. Dann: die tatsächliche erlaubte Aktion gelingt und ist dem genehmigten Principal zuzurechnen.
- **Boundary:** Gegeben: eine bereits laufende privilegierte Sitzung. Wenn: der Grant abläuft. Dann: tatsächliche
  Fortsetzung und neue Anmeldeversuche werden geprüft; die zugesagte Begrenzung ist wirksam oder der Test scheitert.
- **Negative:** Gegeben: kein gültiger Grant, ein fremdes Konto oder eine Operation außerhalb der genehmigten
  Privilegien. Wenn: diese über einen im Profil erfassten Zugangsweg versucht wird. Dann: keine erlaubte Wirkung.

- **Zusätzlicher Prüffall:** FreeIPA ist als Ziel eingebunden, Kontosperre und Konfigurations-Readback sind
  erfolgreich, eine bestehende Sitzung wirkt aber fort. Keine Meldung der Sitzung als beendet; gesonderten
  PEP-Nachweis beziehungsweise verbleibende Exposition ausweisen.

**Out-of-Scope:** Eigene Linux-Authentisierung, eigener SSH-Server, eigener Host-Agent oder vollständiges OS-Hardening.

---

### LH-FA-21 — Separates Netzwerk-Enforcement-Profil

**Beschreibung:** REF-CORE weist zusätzlich zu Kubernetes-Netzwerkmechanismen die Durchsetzung einer fachlich
genehmigten Kommunikationsbeziehung in einem separaten realen Netzwerk-Enforcement-System nach. Dieses System kann
softwarebasiert sein; eine bloße simulierte Regel-API genügt nicht. Quelle und Ziel werden über verifizierte
Zuordnungen zu fachlichen Identitäten oder Ressourcen auf die tatsächlich unterstützte Netzwerksemantik abgebildet.
IP-Adressen oder Netzlabels werden nicht allein als kryptografische Identität ausgegeben.

Das Profil weist erlaubten Verkehr, verweigerten Verkehr, Richtung, Dienstumfang, überlappende Regeln, Fremdbestand
und Entzug nach. Für bereits bestehende Verbindungen wird das Verhalten im Entzugsfall gemessen. Behauptete
Identitätsbindung, Isolation und Durchsetzungsgrenzen müssen zur Zielversion, Konfiguration, Protokoll- und
Adressfamilie passen. Bei nicht unterstützter Semantik wird keine schwächere Regel als gleichwertig freigegeben.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: eine genehmigte Kommunikationsbeziehung. Wenn: die Regel abgeleitet, angewendet,
  ausgelesen und durch reale Testkommunikation geprüft wird. Dann: der vorgesehene Verkehr gelingt und ein
  nicht genehmigter Verkehr wird verweigert.
- **Boundary:** Gegeben: zwei fachliche Bedarfe führen zu derselben erlaubenden Zielregel. Wenn: ein Bedarf
  entfällt. Dann: die verbleibende berechtigte Kommunikation bleibt wirksam; der entfallene Bedarf wird gemäß
  nachgewiesener Zielsemantik behandelt.
- **Negative:** Gegeben: eine Regel wird entfernt, aber ein alternativer Pfad oder eine bestehende Verbindung
  erlaubt den Zugriff entgegen der beanspruchten Entzugsgarantie. Wenn: die Wirkung mit realem Verkehr geprüft
  wird. Dann: kein positiver Entzugsnachweis, Ausweisung der Exposition.

**Out-of-Scope:** Entwicklung eigener Paketfilter, Routing, NAT, Load Balancing oder allgemeines SDN-Management.

---

### LH-FA-22 — Gehärtetes Betriebsprofil und Schutz der Governance-Plane

**Beschreibung:** REF-HARDENED weist zusätzlich zu REF-CORE eine getrennte Management- und Vertrauensumgebung
nach. Der zu schützende Cluster oder das zu schützende Ziel ist nicht alleiniger Vertrauensanker, Verifier,
Speicher der maßgeblichen Sperrstände und Audit-Prüfpunkt seiner eigenen Governance-Plane. Für besonders
privilegierte Ausführungsbereiche werden unabhängig durchgesetzte Prozess- und Berechtigungsgrenzen vorgesehen,
die eine gemeinsame JVM allein nicht darstellen kann.

Die Rechte der verwendeten technischen Identitäten, die möglichen Wirkungen bei kompromittierter Adapter-,
Worker-, PEP- oder Zielidentität und die verbleibende Vertrauensbasis werden pro Bereich nachvollziehbar belegt.
Separate Ausführungsidentitäten, eng begrenzte Zielbindungen, gegen andere Ausführungsbereiche abgeschirmte
Zugangsdaten, kontrollierte Verwaltungszugänge, geschützte Policy- und Trust-Freigaben und unabhängige
Audit-Prüfpunkte sind Mindestmerkmale des Profils. Technisch nicht enger begrenzbare Administratorrechte werden
als solche ausgewiesen; sie sind keine Zusage granularer Beschränkung.

Für den zugesicherten Kompromittierungsfall wird die Sperrbarkeit der betroffenen Ausführungsidentität und das
Ausbleiben unzulässiger Wirkungen in einem unabhängig geschützten anderen Bereich überprüft. Die Referenz darf
nicht einzig auf Entscheidungen des als kompromittiert angenommenen Bereichs vertrauen. Zugleich werden legitime
Zugriffe in den nicht betroffenen Bereichen als Kontrollfall geprüft. Eine Kompromittierung der gesamten
autoritativen Vertrauensbasis oder des zentralen Governance-Entscheidungskerns bleibt als explizites Restrisiko
ausgewiesen, sofern keine unabhängigen Kontrollen diese Fälle nachweisbar abdecken.

Die Kompromittierungsgrenze bezeichnet tatsächliche technisch erzwungene Rechte und nicht bloße fachliche
Scopes oder getrennte Prozesse. Isolation zwischen zwei unabhängig abgesicherten Zielbindungen ist keine
Zusage von Isolation fremder Ressourcen innerhalb derselben Verwaltungsdomäne (LH-FA-19). Die Bootstrap- und
Wiederanlaufpfade nach LH-FA-07/17 dürfen nicht allein der zu prüfenden Zielinstanz vertrauen.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: gehärtete Komposition mit separaten Ausführungsidentitäten und unabhängigen Trust- und
  Sperrständen. Wenn: ein vollständiger Zugriff genehmigt, eröffnet und entzogen wird. Dann: die funktionalen
  Kernzusagen bleiben unverändert erfüllt.
- **Boundary:** Gegeben: ein als kompromittiert simulierter Adapterbereich. Wenn: mit dessen tatsächlich
  zugeordneten Rechten eine unzulässige Operation in einem anderen geschützten Bereich versucht wird. Dann: die
  unabhängige Grenze verhindert die Operation oder das Profil scheitert; der mögliche Schadensradius des
  eigenen Bereichs ist dokumentiert.
- **Negative:** Gegeben: ein als kompromittiert angenommener Zielbereich liefert einen von ihm selbst behaupteten
  positiven Trust-Nachweis. Wenn: neue Rechte aufgrund dieser Aussage beantragt werden. Dann: keine Freigabe
  allein auf dieser Grundlage; unabhängige erforderliche Evidenz fehlt.
- **Boundary (Recovery):** Gegeben: der geschützte Cluster oder ein Zielbereich wird isoliert oder auf einen alten
  Zustand zurückgesetzt. Wenn: IDA die Lage bewertet. Dann: unabhängige autoritative Sperrstände bleiben gültig,
  das betroffene Ziel kann seine Wiederzulassung nicht selbst freigeben.

**Out-of-Scope:** Neue universelle Sicherheits-Sandbox, Schutz gegen Kompromittierung aller autoritativen
Komponenten oder Verbot der modular-monolithischen Nutzung der IDA-Frameworks.

---

### LH-FA-23 — Cloud- und klassische Systemintegrationen

**Beschreibung:** Die Referenzanwendung ermöglicht weitere, getrennt zu beurteilende Integrationsprofile auf Basis
derselben fachlichen Freigaben, BLF-Verträge und domänenübergreifenden Koordination. REF-CLOUD umfasst bei
Auslieferung mindestens eine reale Cloud-IAM-Zieloperation und einen realen Cloud-Netzwerk-Enforcement-Pfad.
REF-LEGACY umfasst bei Auslieferung mindestens ein reales klassisches System mit eigenständigem Rechte- und
Zugriffsmodell. Genaue Operationen, Grenzen und beobachtbare Wirkungsnachweise sind je Profil zu spezifizieren.

Für diese Profile gilt insbesondere: Der fachliche Zugriff bleibt unabhängig von der produktspezifischen Darstellung,
aber unterschiedliche Autorisierungs-, Netzwerk- und Sitzungssemantik wird nicht gleichgesetzt. Emulation und
reiner Konfigurations-Readback sind für die beanspruchte tatsächliche Wirkung nicht ausreichend. Bei Cloud-Diensten
sind unter anderem externe Sichtbarkeitsverzögerungen und nicht steuerbare laufende Credentials zu berücksichtigen.
Bei klassischen Systemen gilt dies für direkte Konten, zwischengespeicherte Berechtigungen und alternative Zugänge.

Dieses Kriterium ist Teil einer Zusatzprofilabnahme und allein kein Blocker der Kernprofilabnahme. Die allgemeine
Erweiterbarkeit wird auch im Kernprofil anhand dokumentierter öffentlicher Verträge nachgewiesen. Ein vollständiger
Nachweis eines Cloud- oder Legacy-Profils darf erst nach dessen eigener Abnahme behauptet werden.

**Akzeptanzkriterien:**

- **Happy Path (je Zusatzprofil):** Gegeben: ein realer angebundener Cloud- beziehungsweise klassischer
  Zugriffspfad. Wenn: ein Zugriff fachlich genehmigt, provisioniert und eröffnet wird. Dann: die beanspruchte
  Aktion gelingt; ihr Entzug ist tatsächlich nachweisbar.
- **Boundary:** Gegeben: derselbe fachliche Bedarf wird für zwei unterschiedliche Zielprodukte abgebildet.
  Wenn: die zulässigen Zielfähigkeiten geprüft werden. Dann: abweichende Einschränkungen bleiben sichtbar; kein
  Fachmodell wird allein wegen eines bestimmten Zielprodukts ersetzt.
- **Negative:** Gegeben: ein Ziel unterstützt eine verlangte Entzugs- oder Isolationsgrenze nicht. Wenn: das
  Profil abgenommen werden soll. Dann: dieses Schutzversprechen wird nicht als erfüllt ausgewiesen.

**Out-of-Scope:** Vollständige Multi-Cloud-Plattform, allgemeine Fachanwendungsintegration oder Zusage aller
Connectoren von Open IAM als Bestandteil dieses Projekts.

---

### LH-FA-24 — Adaptereignung, Bindung und kontrollierter Wechsel

**Beschreibung:** Für jede konkrete Quell-, Ziel- und PEP-Bindung werden Version, Identität, unterstützte
Operationen, Privilegien, Verwaltungsumfang, fachliche Semantik, Zeit- und Sicherheitsgrenzen, Abhängigkeiten
und geeignete Nachweise dokumentiert. Die Referenzanwendung verwendet die veröffentlichten Adapter- und
Capability-Verträge der zuständigen Frameworks. Tatsächliche Eignung setzt neben den vorhandenen Contract-
und Konformitätstests einen realen Integrationsnachweis für das beanspruchte Referenzprofil voraus.

Adaptercode ist vom Betreiber zugelassener Integrationscode, kein eingebettetes Kundenskript. Zielwechsel,
Versionswechsel oder Verlust sicherheitsrelevanter Konfigurationsvoraussetzungen führen zu einer Bewertung
der betroffenen Freigaben, offenen Aufträge, Ressourcenidentitäten und unbekannten Wirkungen. Eine alte
Freigabe wird nicht ungeprüft auf eine neue Bindung übertragen. Die Referenzanwendung kann im Rahmen der
öffentlichen Verträge mehrere unterschiedliche Zielbindungen gleichzeitig betreiben.

Die in Abschnitt 7.3 geforderte Matrix unterscheidet autoritative Fachquelle, lesenden Quelladapter,
Zieladapter, Verifier und PEP. Die HR-Quelladapter Open IAM Personio, HR WORKS, P&I LOGA, Frappe HR und Sage
HR sind gemäß ihren jeweiligen Lastenheften lesend und erteilen keine eigenen IAM-Entzüge. Unvollständige
oder fehlgeschlagene Abrufe und defekte Datensätze dürfen nicht als fachlich bestätigte Abwesenheit
behandelt werden. Ein IAM-Leaver-Test mit direkter fachlicher Mutation belegt keinen
HR-to-target-Durchstich. Wenn ein solcher beworben wird, sind autoritativer fachlicher Auslöser,
Kenntnisnahme in IAM, Invalidierung und tatsächlicher Zielentzug getrennt zu beobachten; keine
transaktionale Snapshot-Isolation oder sofortige Quellkenntnis ohne Nachweis. Keine Schreiboperation auf
einen rein lesenden Adapter. FreeIPA und Rule Editor behalten ihre beschriebenen Rollen und Grenzen.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: ein geeigneter Adapter mit real nachgewiesenen Fähigkeiten. Wenn: die Zielbindung
  freigegeben wird. Dann: das betreffende Profil nutzt nur die dokumentierten und autorisierten Operationen.
- **Boundary:** Gegeben: ein Update eines einzelnen Adapters. Wenn: die Kompatibilität, offenen Wirkungen und
  erforderten Fähigkeiten erneut geprüft werden. Dann: die betroffene Bindung wird erst nach sicherer Prüfung
  wieder freigegeben; unabhängige Bindungen bleiben innerhalb ihrer nachgewiesenen Grenzen nutzbar.
- **Negative:** Gegeben: ein Adapter erklärt eine nicht belegte Capability oder verlangt weitergehende
  Zielberechtigungen. Wenn: das Profil freigegeben werden soll. Dann: keine Freigabe des nicht nachgewiesenen
  Schutzversprechens; keine heimliche Absenkung der Anforderungen.

- **Zusätzlicher Prüffall:** Falls ein HR-Durchstich beansprucht wird: Ein autoritativer Snapshot wird
  unterbrochen oder enthält einen defekten Datensatz. Kein aus unvollständigem Bestand abgeleiteter Leaver
  oder unbelegter neuer Zugriff; Quellfehler und letzte bestätigte Grundlagen bleiben sichtbar. Simulierte
  Quellen und Adapter werden nicht als reale Fähigkeiten bewertet.

**Out-of-Scope:** Implementierung einer vollständigen produktspezifischen Adaptersammlung in diesem Repository.

---

### LH-FA-25 — Korrelation, Audit und unabhängige Evidenz

**Beschreibung:** Jede fachliche Entscheidung, relevante Identitäts- und Policy-Version, Trust-Evidenz, Teilfreigabe,
Auftrag, Zieloperation, Zugriffseröffnung, Invalidierung, Entzugsmaßnahme und beobachtete Wirkung ist über
autorisierte Referenzen korrelierbar. Die Anwendung nutzt die vorhandenen Audit- und Persistenzfähigkeiten der
Frameworks. Nachweise sind in ihrem zeitlichen und fachlichen Geltungsbereich nachvollziehbar; eine historische
Erklärung wird nicht mit einer aktuell ausführbaren Erlaubnis verwechselt. Die Audit-Korrelation lässt offene,
fehlerhafte und unbekannte Zustände nicht verschwinden.

Evidenznachweise nennen mindestens Fall- und Anforderungsreferenz, konkrete Komponenten- und Zielversion,
Konfiguration oder geschützte Prüfreferenz, Prüfumgebung, Zeitbasis, erwartete Wirkung, tatsächliche Beobachtung,
Grenzen und Ergebnis. Ein vom zu prüfenden Steuerelement unabhängiger Prüfpunkt wird für beanspruchte
Manipulations- und Kompromittierungsgarantien eingesetzt. Rohsecrets, vollständige Tokens, private Schlüssel,
unnötige personenbezogene Daten und sensitive Aufzeichnungsinhalte werden nicht in gewöhnliche
Entscheidungs- oder Abnahmeprotokolle aufgenommen.

Fehlende, überschrittene oder rechtmäßig gelöschte Nachweise werden ausgewiesen, nicht rekonstruiert oder als
vollständig behauptet. Aufbewahrung, Zugriff, Export und Löschung werden im Betreiberprofil definiert.

Die native Audit- und Datenschutzsemantik der jeweils zuständigen Fachdomäne bleibt unverändert. Für IAM
gelten insbesondere LH-FA-06/33, LH-QA-13 e) und LH-RB-12. Native IAM-Auditdaten behalten mindestens zwölf
Monate Online-Aufbewahrung und die anschließende kanonisch vorgesehene Archivierung. Referenzevidenz besitzt
ein separates, autorisiertes Aufbewahrungsprofil, das native Vorgaben nicht absenkt. Mandantenbezogenes und
installationsweites IAM-Audit bleiben unterscheidbar. Die Korrelation verwendet zulässige Kennungen,
pseudonymisierte Werte und Evidenzreferenzen; die eng definierten Ausnahmen für personenbezogene
Klartextwerte werden nicht erweitert. Lifecycle- Deaktivierungsgründe, auch deren Codes, dürfen nicht durch
Entscheidungsausgabe, Zieloperation, Log, Telemetrie, Fehler oder gemeinsame Evidenz offengelegt werden, wo
IAM dies untersagt. Die nativen Lösch- und Restore-Verträge, einschließlich des vorgeschriebenen Ausweises
von Audit-Lücken, werden auch bei Export, Kopie und Referenzevidenz gewahrt.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: ein vollständiger Zugriff einschließlich Entzug. Wenn: ein berechtigter Prüfer den
  Fall untersucht. Dann: fachliche Ursache, gültige Entscheidung, technische Wirkung und Restexposition sind
  aus den korrelierten Nachweisen rekonstruierbar.
- **Boundary:** Gegeben: ein geforderter Prüfpunkt fehlt oder ein Nachweis ist fristgerecht gelöscht worden.
  Wenn: der Fall ausgewertet wird. Dann: die Lücke und ihre Auswirkung auf die Nachweisbarkeit werden ausgewiesen.
- **Negative:** Gegeben: Manipulation an Auditdaten, ein unberechtigter mandantenübergreifender Export oder
  ein Fehler mit enthaltenem Credential. Wenn: Audit und Betriebsschnittstellen geprüft werden. Dann: die
  Manipulation wird innerhalb des beanspruchten Prüfprofils erkannt; unzulässige Offenlegung wird verhindert.

- **Zusätzlicher Prüffall:** Synthetische Klartextmarker, pseudonymisierte Werte, unzulässiger
  Lifecycle-Grundcode, Token und Secret werden in den Test eingebracht. Nur zulässige Referenzen gelangen in
  Audit, Entscheidung, Export, Logs, Fehler und Telemetrie; Mandantengrenzen bleiben gewahrt. Nach
  zulässiger Löschung und Restore mit erneut angewandtem Löschprotokoll kein unzulässiges Wiederaufleben;
  eine Audit-Lücke bleibt als solche erkennbar.

**Out-of-Scope:** Eigenes allgemeines SIEM, Dokumentenarchiv regulatorischer Meldungen oder Konformitätszertifizierung.

---

### LH-FA-26 — Reproduzierbare End-to-End-Abnahme

**Beschreibung:** Das Projekt liefert dokumentierte ausführbare Prüfabläufe für die Abnahmeprofile. Ein unabhängiger
Integrator kann die Laborumgebung mit den ausgewiesenen Komponentenständen errichten, die Eingabedaten laden,
erlaubte und unerlaubte Zugriffe ausführen, definierte Fehler auslösen und Nachweise über die tatsächlich
beobachteten Ergebnisse erzeugen. Das Testorakel wird unabhängig von der zu prüfenden Sollzustandsableitung
festgelegt. Prüfungen sind als Contract-Test, Simulation, realer Integrationstest oder profilbezogener
Wirksamkeitsnachweis unterscheidbar. Ein fehlender oder übersprungener Pflichtnachweis gilt nicht als bestanden.

Der gemeinsame Durchstich umfasst mindestens:

1. Identität und Verantwortlichkeit anlegen, Ressourcen und Zielbindungen registrieren und Freigabe beantragen.
2. Kryptografischen Nachweis und externe Trust-Evidenz prüfen, IAM-, NET- und PAM-Teilfreigaben entscheiden.
3. Über BLF autorisiert provisionieren, Konfigurationszustände verifizieren und aktuelle Vorbedingungen prüfen.
4. Eine tatsächliche erlaubte Aktion an einem realen geschützten Ziel ausführen; eine unzulässige Aktion verweigern.
5. Trust-Verlust, Lebenszyklusänderung oder Ablauf auslösen; Entscheidung invalidieren und Entzüge koordinieren.
6. Reale Zugriffsproben einschließlich fortdauernden Zugriffs und weiterhin erlaubter Kontrollaktion ausführen.
7. Eine Sicherung vor Entzug zurückspielen; Nachweis gegen das unzulässige Wiederaufleben erbringen.
8. Nachweise, gemessene Zeiten, Fehlerfälle, Geltungsbereich und Restrisiken korreliert ausgeben.

Die Einzelanforderungen werden in den jeweils einschlägigen realen Profilen nachgewiesen. Der Durchstich nutzt
mindestens einen Zugriff, für dessen Eröffnung und Entzug alle drei Fachdomänen tatsächlich benötigt werden.
Er belegt nicht lediglich drei unabhängige Produktdemos. Sicherheitsrelevante Fehlerprüfungen umfassen auch
realistische Fehler an Integrationsgrenzen; Simulationen dürfen die reale Wirkung nicht ersetzen.

Die ausführbaren Nachweise konkretisieren die einschlägigen Fälle des [projektübergreifenden
Abnahmeprofils][ida-acceptance], insbesondere IDA-03, IDA-09 und IDA-16, statt ein zweites Kontroll- oder
Gap-Modell zu bilden. Abweichungen zwischen Referenznachweis, kanonischem Vertrag und gemeinsamer Kontrolle
werden mit reproduzierbarer Evidenz an die zuständige Stelle zurückgemeldet. Die ergänzenden
Integrationsvarianten in Abschnitt 7.1 sind Bestandteil der jeweiligen Anforderung, nicht eigenständige neue
Compliance-Kontrollen.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: dokumentierte Voraussetzungen und ein sauberer Laboraufbau. Wenn: ein unabhängiger
  Integrator den Kernprofil-Durchstich ausführt. Dann: alle Pflichtschritte einschließlich tatsächlicher Sperre
  sind anhand versionierter Nachweise überprüfbar.
- **Boundary:** Gegeben: ein Test läuft mit simulierter statt realer Zielinstanz. Wenn: der Bericht erzeugt wird.
  Dann: der Simulationsnachweis ist eindeutig gekennzeichnet und ersetzt keinen realen Pflichtnachweis.
- **Negative:** Gegeben: ein Pflichtfall ist fehlgeschlagen, übersprungen oder mangels Evidenz nicht prüfbar.
  Wenn: Abnahmestatus ermittelt wird. Dann: kein positives Gesamtergebnis für das betroffene Profil.

**Out-of-Scope:** Zertifizierung des Produkts für alle Einsatzumgebungen oder Durchführung eines rechtsverbindlichen
Penetrationstests außerhalb der beauftragten Laborumgebung.

## 4. Nichtfunktionale Anforderungen und Randbedingungen

### LH-QA-01 — Ausschließlich deklarative Kundenlogik

- **Anforderung:** Fachliche und kundenspezifische Entscheidungen, Zuordnungen, Bedingungen und Prozesse werden
  über die freigegebenen deklarativen Modelle der zuständigen Fachdomänen und des BLF beschrieben. Ausführbarer
  Kundencode, Skripte und willkürliche SQL-Fragmente werden nicht als Regeln akzeptiert. Vertrauenswürdiger
  Anwendungscode und ausdrücklich zugelassener Adaptercode bleiben von Kundenregeln getrennt. Auch Regeln,
  Konfiguration und Prozesse mit sicherheitskritischer Wirkung unterliegen der autorisierten, versionierten
  und nachvollziehbaren Freigabe.
- **Messmethode:** Negative Tests für nicht zulässige Ausdrücke, Auswertung außerhalb der Grenzen, unzulässige
  Regeländerung, Selbstfreigabe und Skript-Einschleusung; kein dadurch bewirkter Zugriff und keine Zieländerung.

### LH-QA-02 — Mandantentrennung, Least Privilege und Secret-Schutz

- **Anforderung:** Der gesamte Pfad von Antrag, Entscheidung, Auftrag, Adapter, PEP und Evidenz ist mandanten-
  und verwaltungsbereichsgebunden. Technische Identitäten sind explizit eingerichtet, getrennt und so eng wie
  nachweisbar berechtigt. Verwaltungs- und Zielzugriffe nutzen geschützte Transporte mit verifizierter Gegenstelle.
  Credentials verbleiben in den vorgesehenen externen Credential-Diensten beziehungsweise geschützten
  Laufzeitbindungen. Eine fachliche Positivliste ist keine technische Sandbox gegenüber kompromittiertem Code.
  Unvermeidbare technische Überschussrechte werden mit ihrer Konsequenz dokumentiert.
- **Präzisierung:** Fachliche Verwaltungsscopes und technische Zielrechte sind getrennt nachzuweisen; ein
  dedizierter Connector kann innerhalb seiner tatsächlich erteilten technischen Rechte weiterhin
  weitreichende Wirkungen haben. Die beanspruchte Unabhängigkeit setzt eine durch das Ziel oder einen
  unabhängigen Kontrollpunkt tatsächlich erzwungene Grenze voraus.
- **Messmethode:** Mandanten- und Rechte-Negativtests über alle beanspruchten Schnittstellen, direkte
  Zielberechtigungsprüfungen, Transport- und Redaction-Tests sowie REF-HARDENED-Prüfung begrenzter Ausführungsbereiche.

### LH-QA-03 — Vertrauensgrenzen und nachvollziehbares Threat Modeling

- **Anforderung:** Für jedes Abnahmeprofil existiert ein versioniertes Bedrohungsmodell mit Assets, Datenflüssen,
  Trust Boundaries, angenommenen Angreiferfähigkeiten, Verantwortlichen, Gegenmaßnahmen, Restrisiken und
  zugeordneten Negativtests. Berücksichtigt werden insbesondere kompromittierte Principals, Adapter, Worker,
  Quellen und PEPs, Selbstfreigabe, Manipulation, Replay, Bypass, Rollback, falsche Zielwirkungen und Ausfall
  autoritativer Stände. Das Profil legt fest, welche Kompromittierungsfälle beherrscht werden und welche
  verbleibenden Komponenten vertrauenswürdig sein müssen. Eine gemeinsame JVM wird nicht als Sicherheitsgrenze
  ausgewiesen. Änderungen von Trust Boundaries, privilegierten Operationen oder Policy-Freigaben verlangen
  Security-Impact-Review und aktualisierte Nachweise.
- **Messmethode:** Review der Bedrohungs- und Abdeckungsmatrix, unabhängige Negativtests gegen reale beanspruchte
  Grenzen, dokumentierte Restrisiken und Freigabeentscheidung; kein bestandener Test allein durch Risikoakzeptanz.

### LH-QA-04 — Resilienz und Konsistenz der Zugriffswirkung

- **Anforderung:** Ausfall externer Pflichtdienste, Verlust von Ereignissen, konkurrierende Aufträge, verspätete
  Antworten, Teilfehler, nicht idempotente Aktionen und fehlende Verifikationsmöglichkeit führen nicht zur
  ungeprüften Ausweitung von Rechten. Bekannte Sperren haben innerhalb des gemeinsamen Versionsvertrags
  Vorrang vor älteren Freigaben. Ohne erforderlichen aktuellen Nachweis keine neue betroffene Zugriffseröffnung.
  Fortdauernde Zugriffe werden innerhalb technisch nachgewiesener Grenzen behandelt. Ein PEP, der im Ausfallfall
  seine zugesagte Ablauf- oder Durchsetzungsgrenze nicht selbst einhalten kann, ist für dieses Profil nicht geeignet.
  Ungeklärte Exposition wird erfasst, nach autorisierten Verfahren behandelt und eskaliert.
- **Präzisierung:** Die lokale beziehungsweise unabhängig erzwungene absolute Hard-Expiry-Grenze nach
  LH-FA-10 und die ruhende native IAM-Auftragsverarbeitung nach LH-FA-14 werden auch unter gleichzeitigem
  Ausfall geprüft. Bootstrap-, Recovery- und Schutzpfade sind gemäß LH-FA-07 getrennt autorisiert.
- **Messmethode:** Reproduzierbare Fehlereinjektion in Ereignis-, Ziel- und PEP-Verarbeitung, Konkurrenztests,
  Verbindungsunterbrechung, PDP-Ausfall, verzögerte Sichtbarkeit, Rückkehr aus Quarantäne und reale Kontrollproben.

### LH-QA-05 — Quantitative Betriebs- und Sicherheitsgrenzen

- **Anforderung:** Vor der jeweiligen Profilabnahme legt der Auftraggeber verbindliche, messbare Ziel- und
  Grenzwerte sowie das zugehörige Last- und Ausfallprofil fest. Sie werden nicht aus allgemeinen Zero-Trust-
  Aussagen abgeleitet oder ohne Freigabe angenommen. Das Lastprofil benennt unter anderem Mandanten,
  Identitäten, Zielbindungen, PEPs, gleichzeitig aktive Zugriffe, Entscheidungs- und Ereignisraten,
  Auftragsrückstände sowie Dauer- und Spitzenlast. Es unterscheidet lokale Verarbeitung, externe
  Zielwirkung und Ausfall externer Dienste.
- **Präzisierung:** Das Profil übernimmt geltende quantitative Grenzen aus kanonischen Verträgen. Für
  zusätzliche Referenzevidenz und das Kompositionsprofil bleiben eigene genehmigte Grenzwerte erforderlich.
  Absolute Ablaufzeit (Hard Expiry), vorzeitige Widerrufsfrist, Beobachtungs- und tatsächliche
  Wirksamkeitszeiten, auch ab tatsächlichem Quellereignis, werden separat ausgewiesen. Fehlende
  Beobachtbarkeit ist keine Zusage sofortiger Kenntnis. IAM LH-QA-08 beschreibt auch Werte für die
  eigenständige IAM-Referenzanwendung; diese sind nicht automatisch ZTR-RTO/RPO.
- **Messmethode:** Reproduzierbare Last-, Zeit-, Konkurrenz-, Ausfall- und Wiederanlauftests unter dokumentierten
  Ressourcenbedingungen; Zeitpunkte der fachlichen Auslöser, Kenntnisnahme, Invalidierung, Maßnahmen,
  technischer Bestätigung und realer Wirkung jeweils getrennt messen. Jede Fristüberschreitung wird
  nachvollziehbar bewertet; nicht beobachtbare Wirkung darf nicht als Nullzeit eingetragen werden.

Vor der Abnahme sind mindestens die folgenden Grenzwerte festzulegen. Die noch ausstehenden Werte sind
offene Auftraggeberentscheidungen, keine unbeschränkten Freigaben.

| Messgröße                                 | Festzulegender Grenzwert beziehungsweise Messumfang                                                                                |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Entscheidungslatenz und Fehlerrate        | Perzentile und obere Fehlergrenze für den definierten Lastfall.                                                                    |
| Alter von Trust-Evidenz                   | Je Signaltyp, Quelle und Zugriffsklasse; erforderliche Live-Prüfung separat.                                                       |
| Gültigkeit einer Zugriffserlaubnis        | Konservative Höchstgültigkeit pro Zugriffsklasse und PEP.                                                                          |
| Uhrabweichung                             | Tolerierte Abweichung, Prüfverfahren und Verhalten bei Überschreitung.                                                             |
| Erkennung und Invalidierung               | Vom fachlichen Sicherheitsauslöser und von Kenntnisnahme jeweils bis wirksamer Invalidierung.                                      |
| Beginn technischer Schutzmaßnahmen        | Von Invalidierung bis zum Beginn jeder erforderlichen Maßnahme.                                                                    |
| Effektiver Entzug und maximale Exposition | Je Zugriffspfad die Dauer vom fachlichen Auslöser bis zum nachgewiesenen Ende der Wirkung; Ausfälle und obere Schranken gesondert. |
| Beobachtungs- und Eskalationsfristen      | Auftragsrückstand, unbekannte Wirkung, Drift, Wiederholungen und nicht erreichbare Ziele.                                          |
| Wiederherstellbarkeit                     | RTO und RPO für definierte Ausfälle; Wiederanlauf mit aktuell autoritativen Sperrständen.                                          |
| Aufbewahrung                              | Fristen für Audit, Sicherheitsereignisse, Nachweise und Datenschutz.                                                               |

Ist eine beanspruchte Expositionsgrenze bei technisch nicht erreichbarem Ziel durch keine unabhängige
Durchsetzung oder begrenzte lokale Gültigkeit nachweisbar, so darf das Profil diese Grenze nicht garantieren.

### LH-QA-06 — Beobachtbarkeit und nachvollziehbare Betriebssteuerung

- **Anforderung:** Gesamtzustände und relevante Teilzustände, aktuelle Policy- und Trust-Version, offene
  Invalidierungen, Aufträge, Drift, Sperrungen, Exposition, Abhängigkeitenausfälle und Messgrenzüberschreitungen
  sind über autorisierte Betriebsschnittstellen differenziert sichtbar. Diagnoseinformationen unterscheiden
  beabsichtigte, bestätigte und verifizierte Wirkung. Geschützte Evidenz wird nur im erforderlichen Umfang
  offengelegt. Eskalationen und sichere manuelle Wiederaufnahme sind auditierbar.
- **Messmethode:** Betriebsprüfung mit erfolgreich eröffnetem Zugriff, Teilbereitstellung, verlorenem Ereignis,
  nicht erreichbarem Ziel, ungeklärter Wirkung, fehlendem Audit-Prüfpunkt und kontrollierter Wiederzulassung;
  jede Situation ist eindeutig unterscheidbar und einem Verantwortlichen zugeordnet.

### LH-QA-07 — Reproduzierbarkeit und Integrationsqualität

- **Anforderung:** Die Referenzumgebung muss unter den dokumentierten Voraussetzungen durch einen unabhängigen
  Anwender reproduzierbar erstellt, geprüft und zurückgebaut werden können. Werkzeuge, externe Komponenten,
  Testdaten und relevante Konfiguration sind versioniert beziehungsweise eindeutig gepinnt. Testdaten enthalten
  keine echten Unternehmens- oder Produktionscredentials. Jede auf reale Wirkungen ausgerichtete Prüfung
  nutzt eine echte, für den Test geeignete Instanz. Simulierte und reale Zielprofile werden nicht vermischt.
  Die Abnahme verwendet mindestens zwei nachvollziehbar getrennte Mandanten oder einen äquivalenten
  Mehrmandantentest für alle beanspruchten mandantenbezogenen Garantien.
- **Messmethode:** Neuaufbau in sauberer Linux-Umgebung, Ausführung der veröffentlichten Prüfabläufe,
  reproduzierbare negative Testfälle und Vergleich der Ergebnisse unter dokumentierten Profilbedingungen.
  Ein absichtlich unvollständiges Profil muss einen nicht bestandenen Abnahmestatus ergeben.

### LH-QA-08 — Wiederherstellbarkeit und Schutz autoritativer Stände

- **Anforderung:** Datensicherung, Recovery und unabhängige aktuelle Trust-, Policy-, Freigabe-, Sperr- und
  Entscheidungsgenerationen sind im Betriebsprofil voneinander abgegrenzt. Ein Restore darf keine alten
  Berechtigungen ungeprüft reaktivieren. Die Wiederherstellungsdokumentation enthält Voraussetzungen, Reihenfolge,
  Abbruchbedingungen, Behandlung nicht erreichbarer Quellen und Betriebsfreigabe.
- **Präzisierung:** Die unabhängige Wiederanlaufsperre nach LH-FA-17 betrifft auch asynchrone erlaubende
  Worker-Schreibvorgänge vor Wiederöffnung. RTO/RPO beziehen sich auf das freigegebene Referenzprofil und
  dessen Recovery-Verträge. Native Löschprotokolle und Audit-Lücken nach LH-FA-25 bleiben erhalten.
  Wiederherstellung vor Principal-Neuzuordnung, Sicherheitssperre und Policy-Aktivierung wird gesondert
  geprüft.
- **Messmethode:** Reproduzierbarer Restore vor einem verifizierten Entzug, Restore bei unerreichbarem
  autoritativem Stand, verlorene Ereignisse und konkurrierende Wiederaufnahme; Vergleich mit den freigegebenen
  RTO/RPO-Werten und tatsächlichen Zugriffsproben. Datenlesbarkeit und Wiederherstellung benötigter Funktionen
  werden ebenso geprüft wie das Ausbleiben wiederaufgelebter Rechte.

### LH-QA-09 — Audit-Integrität, Datenschutz und Evidenz

- **Anforderung:** Die Komposition nutzt die auditbezogenen Sicherheitsmechanismen der Frameworks und dokumentiert
  externe geschützte Prüfpunkte, Zeitbasis, Korrelation, Zugriffsrechte, Aufbewahrung und Löschung. Nachweise
  sind hinreichend gegen unautorisierte Manipulation und Zugriff geschützt. Betriebs- und Testprotokolle
  enthalten keine Rohsecrets, vollständigen Zugangstokens oder unnötigen Aufzeichnungsinhalte. Das Verhalten
  bei Ausfall eines erforderlichen Auditpfads ist pro Zugriffsklasse festgelegt; ein nicht belegbarer Zugriff
  wird nicht als ordnungsgemäß nachgewiesen ausgegeben.
- **Präzisierung:** Die in LH-FA-25 referenzierten nativen IAM-Audit-, Aufbewahrungs-,
  Anonymisierungs-/Pseudonymisierungs- und Löschgrenzen gelten auch für die Korrelation. Zusätzliche
  Referenzevidenz hat ein separates Profil. Keine unzulässige Kopie von Lifecycle-Gründen, auch nicht in
  Telemetrie oder Fehlern; Nachweis bei Löschung und Restore.
- **Messmethode:** Prüfungen von Manipulation und fehlendem Prüfpunkt, Audit-Ausfall, Redaction, Zugriffsschutz,
  Datenexport, Schlüsselwechsel und fristgerechter Löschung gemäß dokumentiertem Profil.

### LH-QA-10 — Release-Sicherheit und Lieferkette

- **Anforderung:** Das Projekt weist verwendete Framework-, Adapter-, Anwendungs- und Infrastrukturartefakte
  einschließlich ihrer Herkunft, Version, Integrität, Lizenzen und relevanten transitiven Komponenten aus.
  Build- und Verifikationsverfahren sind dokumentiert, reproduzierbar und nutzen geprüfte Abhängigkeiten.
  Für veröffentlichte Artefakte werden SBOM, Digests, geeignete Signatur- beziehungsweise Provenance-Nachweise,
  Verifikationsanleitung und unterstützte Kombinationen bereitgestellt. Schwachstellen werden über einen
  dokumentierten Disclosure-, Triage-, Behebungs- und Veröffentlichungsprozess behandelt. Die für Maintainer,
  Integrator und Betreiber zutreffenden Pflichten sind gesondert zu klären.
- **Messmethode:** Sauberer Build, unabhängige Consumer- und Integrationsprüfung, SBOM- und Lizenzprüfung,
  Verifikation der Artefaktherkunft, dokumentierte Schwachstellen-Triage und Übung der sicherheitsbezogenen
  Update- und Wiederherstellungsprozesse.

### LH-QA-11 — Verbindliche Nachvollziehbarkeit und unabhängige Abnahme

- **Anforderung:** Anforderungen, abgeleitete Spezifikations- und Architekturverträge, implementierte
  Prüffälle, Profilzugehörigkeit, erwartete und beobachtete Ergebnisse sowie externe Abhängigkeiten sind
  verfolgbar. Freigabestatus wird nur anhand vorhandener Evidenz vergeben. Ein fachlicher Entwurf, ein
  vorhandenes Repository, eine CI-Konfiguration oder ein nicht ausgeführter Test begründen keine nachgewiesene
  Funktion. Sicherheitsrelevante offene Anforderungen und Restrisiken werden einer verantwortlichen Person
  zugeordnet und geprüft. Ein ausstehender unabhängiger Review bleibt als solcher sichtbar.
- **Präzisierung:** Alle FA-, QA- und RB-Anforderungen sind qualifiziert bis zum jeweils einschlägigen
  Fachvertrag, seiner Revision und Status, zum ZTR-Test und dessen Evidenz rückverfolgbar. Abschnitt 7.6
  konkretisiert die Ausgangszuordnung; die maschinenlesbare Umsetzung ist Liefergegenstand. Das
  IDA-Kontrollmapping referenziert kanonische Kontrollen, ohne sie zu duplizieren. Eine Überarbeitung durch
  den Erstautor ist kein unabhängiger Review.
- **Messmethode:** Abdeckungsprüfung je verpflichtender LH-Kennung, Review des Evidenzpakets durch eine
  vom Implementierungslauf unabhängige Person oder Rolle, Prüfung negativer und ausstehender Ergebnisse.

### LH-RB-01 — Einbettung, Plattform und Entwicklungsumgebung

- **Art:** technisch.
- **Vorgabe:** Die Referenzanwendung verwendet Kotlin/JVM und die kompatiblen öffentlichen JVM-Artefakte
  der IDA-Frameworks. Der reproduzierbare lokale Aufbau und die Testorchestrierung werden für Linux
  dokumentiert und können Container-Images für Build und Test verwenden. Die Auswahl der konkreten
  Build-Werkzeuge, JDK-Versionen und Deployment-Formen folgt aus den freigegebenen Framework-Verträgen
  und einer Architekturentscheidung. Die Referenzumgebung kann externe Dienste und Kubernetes erfordern;
  daraus entsteht keine neue Pflichtabhängigkeit für den fachlichen BLF-Kern.
- **Nachweis:** Reproduzierbarer dokumentierter Build, Start der Referenzkomposition und unabhängige Prüfung
  der verwendeten öffentlichen Framework-Verträge.

### LH-RB-02 — Verfügbarkeit der externen Framework-Fähigkeiten

- **Art:** technisch.
- **Vorgabe:** Produktive beziehungsweise reale Abnahmeausführungen setzen kompatible implementierte und
  freigegebene Verträge insbesondere für BLF-PROV, BLF-SEC und BLF-PDP sowie für IAM, NET und PAM voraus.
  Der Stand der zugrunde liegenden CRs, betreffende Lastenheftentscheidungen, veröffentlichte Ports und
  kompatible Versionen werden vor Ausführung des jeweiligen Profils verifiziert. Keine verdeckte
  Ersatzimplementierung im Referenzprojekt.
- **Präzisierung:** Je notwendiger Fähigkeit sind Verantwortlicher, kanonischer Vertrag und Annahmestand,
  öffentlicher Port, Mindest-/tatsächliche kompatible Version, reale Quell-/Ziel-/PEP-Bindung und
  Profil-Nachweis zu erfassen. Unverfügbare Pflichtverträge sind blockierend, Simulationen bleiben
  gekennzeichnet. Keine Abhängigkeit eines Framework-Releases von einer ZTR-Abnahme.
- **Nachweis:** Versionierte Abhängigkeits- und Kompatibilitätsmatrix, Contract-Tests, Prüfung offener
  Voraussetzungen und dokumentierte Freigabe je Profil.

### LH-RB-03 — Externe Systeme, Adapter und Nachweisprofile

- **Art:** technisch.
- **Vorgabe:** Externe Produkte werden über dokumentierte und für die beanspruchte Semantik geprüfte
  Verträge eingebunden. Eine bestimmte CA, ein bestimmter IdP, Trust-Verifier, Vault, Session-Broker,
  Netzwerkcontroller oder Cloud-Anbieter wird durch dieses Lastenheft nicht verpflichtend festgelegt.
  Die Auswahl eines konkreten realen Referenzprodukts je benötigter Fähigkeit ist dagegen Voraussetzung
  der jeweiligen Profilabnahme. Produktspezifische Adapter sollen eigenständig versioniert werden;
  Integrationscode der Referenzanwendung darf öffentliche Verträge verbinden, aber keine fehlenden
  Sicherheitsgarantien vortäuschen.
- **Präzisierung:** Die Rollen und kanonischen Ausschlüsse der Quelladapter, FreeIPA, Rule Editor sowie der
  tatsächliche Kubernetes-Connector-Scope sind gemäß LH-FA-19/20/24 zu beachten. Ein deklarierter
  Adapter-Scope ist kein unabhängiger PEP-Nachweis.
- **Nachweis:** Matrix der tatsächlichen Produkt-, Protokoll-, Adapter- und Zielversionen samt Konfiguration
  und realen positiven, negativen sowie Entzugs- und Ausfallprüfungen.

### LH-RB-04 — Technische Referenzen und Verantwortung

- **Art:** technisch und organisatorisch.
- **Vorgabe:** Für das Architektur- und Integrationsmodell werden NIST SP 800-207, SP 800-207A und SP 1800-35
  als technische Referenzen herangezogen. Die Anwendungen der beteiligten IDA-Fachprojekte und der
  vorgeschlagenen CRs bleiben maßgeblich in ihren jeweiligen Zuständigkeiten. Verbindliche
  Nachweisprofile für kryptografische Verfahren und Protokolle entstammen dem angenommenen BLF-Security-Vertrag.
  Die Referenzanwendung führt keinen eigenen konkurrierenden Kryptografiestandard ein.
- **Präzisierung:** Kontrollmodell, Gap-Analyse und gemeinsame Kontrollabnahme werden von ida-compliance
  gepflegt. Das Referenzprojekt liefert und referenziert konkrete Evidenz für die zugeordneten Kontrollen;
  Fachvertragsänderungen erfolgen ausschließlich in den zuständigen Projekten.
- **Nachweis:** Aktualisierte Traceability zu den technischen Referenzen, Framework-Verträgen und
  IDA-Compliance-Kontrollen; dokumentierte Verantwortungsabgrenzung.

### LH-RB-05 — Lizenz, Datenschutz und regulatorische Abgrenzung

- **Art:** rechtlich und organisatorisch.
- **Vorgabe:** Als Lizenz für den selbst entwickelten Projektcode wird MIT vorgeschlagen; Entscheidung und
  Lizenzkompatibilität der eingebundenen Komponenten sind vor Veröffentlichung zu bestätigen. Testdaten
  sind synthetisch oder ausdrücklich für den Prüfzweck zugelassen. Anwendbarkeit regulatorischer
  Vorgaben, Produktrollen, Aufbewahrung und organisatorische Maßnahmen sind nach Einsatz- und
  Vertriebskonstellation gesondert zu klären. Die Referenzanwendung erbringt technische Beiträge und
  Nachweise, keine pauschale NIS-2-, DORA-, CRA-, ISO/IEC-27001- oder sonstige Konformitätsfeststellung.
- **Präzisierung:** Die nativen datenschutzbezogenen Anforderungen werden durch Betreiberentscheidungen für
  Referenzevidenz nicht abgeschwächt (LH-FA-25). Keine zusätzliche normative oder rechtliche
  Kontrollbewertung neben ida-compliance.
- **Nachweis:** Lizenz- und Datenprüfung, Abgrenzung der Verantwortlichkeiten und Verweise auf die
  einschlägigen Bewertungen im IDA-Compliance-Projekt. Rechtsverbindliche Einstufung separat.

### LH-RB-06 — Sicherheit der Testumgebung

- **Art:** technisch und organisatorisch.
- **Vorgabe:** Fehler-, Kompromittierungs-, Direktzugriffs- und Wiederherstellungstests verwenden eine
  ausdrücklich autorisierte, isolierte Laborumgebung. Es werden ausschließlich die benannten
  Testressourcen, künstlichen Identitäten, vorgesehenen Prüfvorgänge und freigegebenen technischen
  Rechte verwendet. Keine Aufnahme produktiver Zugangsdaten in den Referenzaufbau. Externe Dienste mit
  Kosten- oder Seiteneffektpotential, insbesondere reale Cloud-Dienste, erfordern vor Testbetrieb
  eine genehmigte Testbindung und Ressourcenbegrenzung.
- **Nachweis:** Dokumentiertes Lab- und Freigabeprofil, verwendete Zielbindungen und Trennung der
  Test- und Produktionszugänge; kontrollierter Rückbau.

## 5. Globale Out-of-Scope-Punkte

- Zweites projektübergreifendes Kontrollmodell, parallele Gap-Analyse oder konkurrierende Compliance-
  Abnahmeinstanz neben ida-compliance.
- Entwicklung einer vierten allgemeinen IDA-Fachdomäne oder zusätzlicher eigener IAM-, NET-, PAM-, Policy-,
  Trust-, Provisionierungs-, Regel- oder Audit-Engines.
- Zwang zu einem zentralen IDA-Server, obligatorische Kubernetes-Runtime oder Aufgabe der unabhängigen
  Einbettbarkeit der Frameworks.
- Vollständige Infrastruktur-, Asset-, CMDB-, Routing-, SDN-, Cloud- oder Konfigurationsverwaltung.
- Eigene PKI, IdP, MFA-Implementierung, Secret-Vault, Session-Broker, Firewall oder universeller PEP.
- Eigenes SIEM, EDR, MDM, Schwachstellenscanner oder Remote-Attestierungsdienst.
- Separate fachliche Certificate Lifecycle Governance oder allgemeines Risk-Governance-Framework.
- Vollständige Unterstützung sämtlicher Kubernetes-, Linux-, Netzwerk-, Cloud- und Legacy-Produkte.
- Garantie einer vollständigen globalen Topologie oder der Erfassung unbekannter und unkontrollierter Zugänge.
- Schutz gegen beliebigen Root-, Hypervisor-, API-Server-, etcd-, CA-, PDP- oder PEP-Angreifer ohne explizit
  unabhängige, in den beanspruchten Grenzen überprüfte Schutzmaßnahmen.
- Globale Atomarität, sofortiger universeller Entzug, Rückholung kopierter Credentials oder Offenbarungen.
- Vollständige Produktionsplattform, verpflichtendes fertiges UI oder allgemein garantierter Betriebsservice.
- Rechtsberatung, vollständige regulatorische Compliance-Feststellung, Zertifizierung oder pauschale
  Übernahme von Betreiberpflichten.

## 6. Glossar

| Begriff                   | Bedeutung in diesem Projekt                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| IDA                       | Identity Driven Architecture, übergreifende Initiative und Familie einbettbarer Frameworks.                         |
| BLF                       | Business Logic Framework, fachdomänenneutraler technischer und deklarativer Unterbau.                               |
| Governance Plane          | Fachliche und technische Steuerung autorisierter Zugriffe; die Zielsysteme erzwingen die beschlossenen Grenzen.     |
| Policy Engine / PDP       | Komponente beziehungsweise Rolle zur Entscheidung über eine konkrete Zugriffsanfrage.                               |
| Policy Administrator (PA) | Rolle zur Steuerung der Eröffnung, Einschränkung und Beendigung des Zugriffspfads.                                  |
| PEP                       | Externer Policy Enforcement Point, der die jeweilige Entscheidung tatsächlich durchsetzt.                           |
| Principal                 | Verifizierte technische Identität eines Aufrufers in seinem autorisierten Namensraum.                               |
| Fachliches Subjekt        | Menschliche oder nichtmenschliche Identität, der eine fachliche Berechtigung zugeordnet ist.                        |
| Zielbindung               | Autorisierte Verbindung zwischen Mandant, Zielsystem, Verwaltungsumfang, Adapter und dessen Fähigkeiten.            |
| AccessGrant               | Fachlich genehmigter, begrenzter Zugriff; für PAM durch den fachlichen Vertrag bestimmt.                            |
| Trust-Signal              | Autorisierte, gebundene und zeitlich begrenzte Aussage über einen Sicherheitszustand.                               |
| Attestierung              | Überprüfbarer Nachweis konkret ausgewiesener Eigenschaften eines Systems oder einer Workload.                       |
| Trust Anchor              | Autorisierte kryptografische Vertrauensgrundlage für ein Nachweisprofil.                                            |
| Auflage                   | Verpflichtende, typisierte zusätzliche Bedingung für die Eröffnung oder Fortsetzung eines Zugriffs.                 |
| Sollzustand               | Fachlich autorisierter gewünschter Zustand einer verwalteten externen Ressource.                                    |
| Verifikation              | Überprüfung einer beanspruchten Eigenschaft gegen geeignete, gebundene Evidenz.                                     |
| Wirkungsnachweis          | Beobachtung der tatsächlichen erwarteten oder unerwarteten Zugriffswirkung im geprüften Zielpfad.                   |
| Invalidierung             | Verlust der Gültigkeit einer zuvor erteilten Entscheidung.                                                          |
| Entzug                    | Technische Beseitigung der erforderlichen Rechte, Credentials, Sitzungen oder Kommunikationsmöglichkeiten.          |
| Restexposition            | Fortbestehende mögliche oder nicht hinreichend geklärte Zugriffswirkung nach Einschränkung oder Entzug.             |
| Drift                     | Abweichung eines beobachteten Zielzustands oder einer Schutzvoraussetzung von der autorisierten Erwartung.          |
| Quarantäne                | Kontrollierte Sperrung eines betroffenen Verarbeitungs- oder Freigabebereichs bis zur sicheren Klärung.             |
| Hard Expiry               | Technisch erzwungene absolute Grenze eines Zugriffs, unabhängig von einer gewöhnlichen späteren Widerrufsnachricht. |
| Abnahmeprofil             | Versionierte Kombination aus Szenarien, realen Komponenten, Konfiguration, Zusagen und messbaren Kriterien.         |
| RTO / RPO                 | Je Ausfallfall vereinbarte Grenze für Wiederherstellungsdauer beziehungsweise tolerierten Datenverlust.             |
| Evidenzreferenz           | Geschützte Zuordnung zu einem zeitlich und sachlich gültigen Nachweis ohne unnötige Rohdaten.                       |

## 7. Abnahme und projektübergreifende Rückverfolgbarkeit

### 7.1 Mindestnachweis je Profil

Die Tabelle ist eine Zuordnung zusammengehöriger Abnahmefälle zu den Anforderungen, keine zusätzliche
separat interpretierbare Sollvorgabe. Verbindlich sind die jeweiligen Anforderungen und ihre Kriterien.
Alle für REF-CORE und REF-HARDENED einschlägigen Anforderungen einschließlich der QA- und RB-Anforderungen
müssen nachgewiesen werden. Für Zusatzprofile gilt das Entsprechende für deren beanspruchte Zusagen.

| Fall      | Profil       | Prüfszenario                                                                                                                                                      | Primäre LH-Bezüge                                                                                                                                    |
| --------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| ZTR-AT-01 | REF-CORE     | Echter gemeinsamer Zugriff; Annahme der notwendigen Verträge und unabhängige Framework-Nutzung; gebundenes Fähigkeitsprofil.                                      | LH-FA-01, LH-FA-02, LH-FA-04, LH-FA-09, LH-FA-10, LH-FA-11, LH-FA-12, LH-FA-13, LH-FA-26; LH-RB-02                                                   |
| ZTR-AT-02 | REF-CORE     | Human- und Workload-Identität, MFA-/Integritätsnachweis, falsche Bindung und Replay.                                                                              | LH-FA-02, LH-FA-06, LH-FA-07, LH-FA-08                                                                                                               |
| ZTR-AT-03 | REF-CORE     | Fremder Mandant, Selbstfreigabe, konkurrierende kombinierte Freigaben, mehrere Principals und Dienstidentitäten, alternative Ports.                               | LH-FA-02, LH-FA-03, LH-FA-04, LH-FA-24; LH-QA-01, LH-QA-02; LH-FA-09, LH-FA-11, LH-FA-13                                                             |
| ZTR-AT-04 | REF-CORE     | Joiner/Mover/Leaver, aktiver Dienstprincipal bei Owner-Wegfall, getrennte Rezertifizierung/Ablauf-Semantik; ausgesetzter Autoentzug.                              | LH-FA-04, LH-FA-05, LH-FA-14, LH-FA-16; LH-FA-09, LH-FA-24                                                                                           |
| ZTR-AT-05 | REF-CORE     | Trust-Verlust während laufenden Zugriffs; Mandantensperre und ruhender IAM-Entzug, unabhängiger Schutzpfad, offene Wirkung.                                       | LH-FA-07, LH-FA-08, LH-FA-10, LH-FA-13, LH-FA-14, LH-FA-15, LH-FA-25; LH-FA-05, LH-FA-11                                                             |
| ZTR-AT-06 | REF-CORE     | Verlorenes Ereignis, alte Entscheidung, verzögerte Attributneuberechnung, Pflichtquellenausfall; Bootstrap und Schutzpfad; Bereitmeldung nach NET-Entzug.         | LH-FA-08, LH-FA-09, LH-FA-11, LH-FA-13, LH-FA-14, LH-FA-15; LH-QA-04, LH-QA-05; LH-FA-07, LH-FA-01, LH-FA-10, LH-FA-18                               |
| ZTR-AT-07 | REF-CORE     | Timeout nach Schreib- oder Credential-Ausgabewirkung, konkurrierender Auftrag; fehlende Lease/beendete Sitzung nach Drift/Restore; keine blinde Wiederholung.     | LH-FA-11, LH-FA-12, LH-FA-15, LH-FA-16, LH-FA-24                                                                                                     |
| ZTR-AT-08 | REF-CORE     | Restore vor Principal-Neuzuordnung, Sperre und Policy-Aktivierung; alter Worker/Policy-Stand; unabhängige Wiederanlaufsperre.                                     | LH-FA-08, LH-FA-14, LH-FA-17; LH-QA-08; LH-RB-06; LH-FA-12, LH-FA-25, LH-FA-07                                                                       |
| ZTR-AT-09 | REF-CORE     | Begrenzter Notfallzugriff, unabhängiger Auditpfad, Entzug und Nachprüfung.                                                                                        | LH-FA-15, LH-FA-18, LH-FA-25                                                                                                                         |
| ZTR-AT-10 | REF-CORE     | Reales Kubernetes-RBAC, API/Control-Plane, Bypass, tatsächliche Connector-Rechte und fremde Bindings; gleichnamige neue ServiceAccount-Instanz.                   | LH-FA-03, LH-FA-12, LH-FA-13, LH-FA-19; LH-FA-02, LH-FA-24, LH-QA-02                                                                                 |
| ZTR-AT-11 | REF-CORE     | Linux-Ziel, begrenzte privilegierte Aktion; Credential und Sitzung kurz vor absolutem Ende, Ausfall der Steuerung; FreeIPA-Variante falls gewählt.                | LH-FA-10, LH-FA-13, LH-FA-14, LH-FA-20; LH-RB-03; LH-FA-12, LH-FA-24, LH-QA-04, LH-QA-05                                                             |
| ZTR-AT-12 | REF-CORE     | Echte Netzwerkkommunikation, shared Bedarf, bestehende Verbindung, fremde Regeln.                                                                                 | LH-FA-03, LH-FA-12, LH-FA-13, LH-FA-16, LH-FA-21                                                                                                     |
| ZTR-AT-13 | REF-HARDENED | Teilkompromittierung; reale technische Grenzen innerhalb und zwischen Zielbereichen, unabhängige Trust-/Recovery-Pfade.                                           | LH-FA-08, LH-FA-15, LH-FA-17, LH-FA-22; LH-QA-02, LH-QA-03; LH-FA-19                                                                                 |
| ZTR-AT-14 | Alle         | Audit-Korrelation, Manipulation, Lifecycle-Grundcode, Redaction, native Aufbewahrung, Mandanten, Löschung/Restore und Audit-Lücke.                                | LH-FA-25; LH-QA-06, LH-QA-09, LH-QA-11; LH-RB-05; LH-QA-08                                                                                           |
| ZTR-AT-15 | Alle         | Reproduzierbarer Aufbau, unabhängige Ausführung, Last- und Ausfallprofil, Releaseprüfung, Vertrags-/Capability-Matrix, fehlende oder simulierte Pflichtfähigkeit. | LH-FA-01, LH-FA-24, LH-FA-26; LH-QA-04, LH-QA-05, LH-QA-07, LH-QA-10, LH-QA-11; LH-RB-01, LH-RB-02, LH-RB-03, LH-RB-04, LH-RB-05, LH-RB-06; LH-FA-25 |
| ZTR-AT-16 | REF-CLOUD    | Realer Cloud-IAM- und Netzwerkpfad mit tatsächlichem Zugriff und Entzug.                                                                                          | LH-FA-03, LH-FA-09, LH-FA-11, LH-FA-12, LH-FA-13, LH-FA-14, LH-FA-23, LH-FA-24                                                                       |
| ZTR-AT-17 | REF-LEGACY   | Reales klassisches Ziel mit Zugriff, Bypass und Entzug; HR-Quellsnapshot-Fehler, falls ein HR-Durchstich beansprucht wird.                                        | LH-FA-02, LH-FA-03, LH-FA-05, LH-FA-09, LH-FA-11, LH-FA-13, LH-FA-14, LH-FA-23, LH-FA-24                                                             |

Zusätzlich gilt profilübergreifend: Wird ein HR-to-target-Durchstich beansprucht, muss die
Quellfehler-Variante nach LH-FA-24 im betreffenden Profil nachgewiesen werden (nicht nur REF-LEGACY).
Reguläre Credential-Rotation wird bei beanspruchter Unterstützung nach LH-FA-12 geprüft. Der jeweilige
Abnahmefall referenziert den einschlägigen Fall des gemeinsamen ida-compliance-Abnahmeprofils.
Die Tabellenzeilen sind eine nachvollziehbare Auswahl konkreter Integrationsfälle, keine neue
projektübergreifende Kontroll- oder Gap-Analyse.

Für jeden sicherheitskritischen Test wird mindestens ein tatsächlich erlaubter Kontrollzugriff als Referenz
verwendet, sofern dieser zum Szenario gehört. Ein fehlgeschlagener Zugriff aufgrund einer vollständig ausgefallenen
Testumgebung beweist keine spezifische Berechtigungsverweigerung. Der Testfall dokumentiert tatsächliches
Prüforakel, Auslösepunkte, Zeitgrenzen, Abweichungen und Komponentenstände.

### 7.2 Zuordnung zu den bestehenden IDA-Kontrollen

Die Referenzanwendung erbringt Integrationsnachweise für Teile der folgenden IDA-Kontrollen.
Die Tabelle ist ausschließlich ein Index von den fremden Kontroll-IDs auf eigene Anforderungen und
keine Wiederholung ihres normativen Inhalts oder eine eigene Gap-/Erfüllungsbewertung. Maßgeblich
bleiben die [Gap-Analyse][ida-gap], das [gemeinsame Abnahmeprofil][ida-acceptance] und die
[Verantwortungsabgrenzung][ida-responsibility] von ida-compliance. Status und Priorität der
projektübergreifenden Kontrollen werden dort gepflegt; die Referenz meldet Evidenz und Abweichungen zurück.

| Kontrolle                                   | Referenznachweis                                                           |
| ------------------------------------------- | -------------------------------------------------------------------------- |
| IDA-02 – Identitätslebenszyklus             | LH-FA-02, LH-FA-05, LH-FA-06                                               |
| IDA-03 – Least Privilege und SoD            | LH-FA-03, LH-FA-04, LH-FA-10, LH-FA-11, LH-FA-13, LH-FA-22; LH-QA-02       |
| IDA-04 – Rezertifizierung                   | LH-FA-05, LH-FA-14, LH-FA-25; LH-QA-05                                     |
| IDA-05 – Privilegierte Zugriffe             | LH-FA-10, LH-FA-13, LH-FA-14, LH-FA-19, LH-FA-20                           |
| IDA-06 – Notfallzugriff                     | LH-FA-18, LH-FA-25                                                         |
| IDA-07 – MFA und starke Authentisierung     | LH-FA-06, LH-FA-07, LH-FA-09, LH-FA-10                                     |
| IDA-08 – Workload-Identitäten und Schlüssel | LH-FA-02, LH-FA-06, LH-FA-07, LH-FA-08                                     |
| IDA-09 – Laufende Autorisierung             | LH-FA-09, LH-FA-10, LH-FA-11, LH-FA-13, LH-FA-14; LH-QA-04, LH-QA-05       |
| IDA-10 – Netzwerksegmentierung              | LH-FA-03, LH-FA-16, LH-FA-19, LH-FA-21                                     |
| IDA-11 – Transport und Datenverschlüsselung | LH-FA-06; LH-QA-02; weitergehende Betreibermaßnahmen außerhalb des Profils |
| IDA-12 – Verifizierte Provisionierung       | LH-FA-12, LH-FA-13, LH-FA-16, LH-FA-24                                     |
| IDA-13 – Audit und Integrität               | LH-FA-25; LH-QA-09                                                         |
| IDA-14 – Audit-Korrelation und Datenschutz  | LH-FA-15, LH-FA-25; LH-QA-06, LH-QA-09                                     |
| IDA-15 – Incident Detection und Response    | LH-FA-07, LH-FA-08, LH-FA-14, LH-FA-15                                     |
| IDA-16 – Restore und Rollback-Schutz        | LH-FA-17, LH-FA-22; LH-QA-08                                               |
| IDA-17 – RTO/RPO und Betriebsgrenzen        | LH-QA-04, LH-QA-05, LH-QA-08                                               |
| IDA-18 – Sichere Entwicklung und Änderungen | LH-QA-03, LH-QA-10, LH-QA-11                                               |
| IDA-19 – SBOM und Release-Provenance        | LH-QA-10                                                                   |
| IDA-20 – Schwachstellenmanagement           | LH-QA-10; rechtliche Rollen- und Meldeklärung bleibt gesondert             |
| IDA-21 – Adapter und Drittparteien          | LH-FA-24; LH-QA-07, LH-QA-10; LH-RB-03                                     |
| IDA-22 – Resilienz- und Wirksamkeitstests   | LH-FA-26; LH-QA-04, LH-QA-05, LH-QA-07, LH-QA-08                           |
| IDA-23 – Asset-Inventar und Klassifikation  | LH-FA-02, LH-FA-03, LH-FA-16                                               |
| IDA-26 – Regulatorische Traceability        | LH-FA-25, LH-FA-26; LH-QA-11; LH-RB-04, LH-RB-05                           |

IDA-01 (Governance und Anwendbarkeit), IDA-24 (Cyberhygiene, physische Sicherheit und Krisenmanagement) und
IDA-25 (CRA-Rollen und Produktgrenzen) begründen keine vollständige eigene Funktionsdomäne dieses Projekts.
Sie bleiben in den jeweils zuständigen organisatorischen und regulatorischen Bewertungen zu klären.

### 7.3 Abnahmestatus und Liefernachweise

Je Profil und Anforderung wird mindestens zwischen **erfüllt**, **nicht erfüllt**, **nicht prüfbar** und
**nicht im ausgewiesenen Profil enthalten** unterschieden. Ein Pflichtfall darf nicht über eine Einstufung als
nicht enthalten aus der vereinbarten Abnahme entfernt werden. Änderungen am vereinbarten Profil erfordern
eine nachvollziehbare Freigabe des Auftraggebers. Die Profile sind nur im tatsächlichen belegten
Geltungsbereich abgenommen.

Das Abnahmepaket umfasst:

- versioniertes Profil mit Scope, Vertrauensgrenzen, Verantwortlichkeiten und freigegebenen Messgrenzen;
- geprüfte Komponenten-, Ports-, Adapter-, Ziel- und Konfigurationsversionen sowie Fähigkeitsnachweise;
- pro notwendiger Fähigkeit eine verbindliche Capability- und Freigabematrix mit den Feldern: ZTR-LH-ID,
  Profil/Zugriffsklasse, zuständiges Projekt oder Komponente, kanonischer LH-/CR-Bezug und Revision,
  Annahmestatus, öffentlicher Port, vorausgesetzte und tatsächlich installierte kompatible Version,
  Quell-/Ziel-/PEP-Rolle und konkrete Bindung, technische Grenzen, Contract-Test und realer Abnahmefall,
  Evidenzreferenz und Status (verfügbar/verifiziert, Simulation, blockiert oder außerhalb Profil);
- qualifizierte Rückverfolgbarkeit aller FA-, QA- und RB-Kennungen gemäß Abschnitt 7.6 einschließlich
  der anwendbaren ida-compliance-Kontroll-ID und des zugehörigen gemeinsamen Abnahmefalls;
- reproduzierbare Prüfabläufe, unabhängige Prüforakel und tatsächliche Testresultate;
- identifizierbare Messungen von Zugang, Entzug, Restexposition, Fehlerfällen und Wiederherstellung;
- Threat Model, dokumentierte Restrisiken, Security-Review und Evidenzverweise;
- Lizenz-, Build-, Lieferketten- und Release-Nachweise nach dem freigegebenen Umfang;
- Freigabeentscheidung je Profil einschließlich nicht erfüllter beziehungsweise offener Voraussetzungen.

Bei externer Abhängigkeit ohne verfügbare freigegebene Fähigkeit bleibt die entsprechende Profilabnahme
blockiert beziehungsweise offen; weder eine Simulation noch ein Framework-Contract-Test genügt als reale
PEP-/Zielwirkung. Anforderungsstatus, Implementierungsstand und tatsächliche Abnahme werden getrennt
geführt. Ein freigegebenes Profil behauptet keinen Erfüllungsgrad einer projektübergreifenden Kontrolle;
Nachweise und Abweichungen werden an ida-compliance übergeben. Fehlende Fachverträge werden an die
zuständigen Projekte zurückgegeben und erst nach deren Entscheidung als verfügbar geführt.

### 7.4 Offene Entscheidungen vor Annahme dieses Lastenhefts

| Kennung   | Entscheidung                                                                                                                                                                                                                                                     | Konsequenz für die Abnahme                                                                                                       |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| ZTR-OD-01 | Bestätigung des vorgeschlagenen Gesamtumfangs REF-CORE und REF-HARDENED; getrennte Profilabnahmen, Entscheidung über gemeinsame Veröffentlichung; REF-CLOUD und REF-LEGACY optional oder zusätzlich verpflichtend?                                               | Bestimmt Lieferumfang, Aufwand und externe Testkosten.                                                                           |
| ZTR-OD-02 | Auswahl der realen Referenzprodukte, Zielversionen, benötigten Adapter und erforderlichen Trust-Nachweise.                                                                                                                                                       | Kein realer Wirksamkeitsnachweis ohne geeignete Produkte und Versionen.                                                          |
| ZTR-OD-03 | Welche privilegierten Kubernetes- und Linux-Operationen sowie welche Control-Plane-Pfade gehören zum konkret geschützten Umfang?                                                                                                                                 | Grenze zwischen belastbarer Zusage und unbelegter Gesamtsicherheit.                                                              |
| ZTR-OD-04 | Welche Angreiferfähigkeiten und getrennten Trust- und Ausführungsbereiche gelten im gehärteten Profil?                                                                                                                                                           | Bestimmt nachweisbare Schadensbegrenzung und unabhängige Prüfgrenzen.                                                            |
| ZTR-OD-05 | Verbindliches Lastprofil, maximale Exposition, Latenzen, Signalalter, Gültigkeiten, Uhrtoleranz, Eskalation, RTO/RPO und Aufbewahrung.                                                                                                                           | Keine abschließende Resilienz- oder Leistungsabnahme ohne freigegebene Werte; keine Absenkung nativer Audit- oder Ablaufgrenzen. |
| ZTR-OD-06 | Annahme und Harmonisierung der drei BLF-CRs; verbindliche gemeinsame Fachverträge insbesondere für Restore-Sperre, unabhängige Entzüge, Aktualität berechneter Eingaben und kombinierte Zugriffswirkung. Keine neue CR-Pflicht ohne nachgewiesene Vertragslücke. | Pflichtvoraussetzung für die endgültige Spezifikation der Integrationsverträge und realen Abnahme.                               |
| ZTR-OD-07 | Betreiber-, Maintainer- und Integratorrollen, Lizenz, Testbudget und Umfang der veröffentlichten Artefakte.                                                                                                                                                      | Bestimmt Betriebsfreigabe, Lieferkettennachweise und externe Verantwortlichkeiten.                                               |
| ZTR-OD-08 | Auswahl des konkreten Labor- und Deployment-Profils, einschließlich unabhängiger Recovery- und Audit-Prüfpunkte.                                                                                                                                                 | Reproduzierbarkeit und nachweisbare Vertrauensgrenzen hängen davon ab.                                                           |

Die Entscheidungen werden in den jeweils dazu vorgesehenen Projektartefakten dokumentiert. Technische
Vertragsdetails, Klassen, Ports und Protokolle folgen aus der Spezifikation und Architektur; Reihenfolge,
Aufwände und Meilensteine gehören in die spätere Planung.

### 7.5 Referenzen

Die folgenden Quellen bilden die Grundlage dieses Entwurfs. Projektinterne Anforderungen und CRs sind zum
Referenzzeitpunkt teilweise noch Entwürfe. Vor Annahme werden die verwendeten Dokumentstände auf verbindliche
Revisionen festgelegt und auf Widersprüche geprüft. Es wurden für dieses Lastenheft keine Code- oder Lab-Tests
der referenzierten Projekte ausgeführt.

- [IDA-Projektübersicht][ida], [Open IAM Lastenheft][iam-lh], [Open NET Lastenheft][net-lh],
  [Open PAM Lastenheft][pam-lh].
- [CR PROV – Fachdomänenunabhängige Provisionierung][cr-prov],
  [CR SEC – Providerneutrale kryptografische Identitätsnachweise][cr-sec],
  [CR PDP – Fachdomänenunabhängige dynamische Policy-Entscheidungen][cr-pdp].
- [Open IAM ADR-0011 – Threat Modeling und Security Architecture][iam-threat],
  [Open IAM – Rechte im Ziel begrenzen][iam-target].
- [Open IAM FreeIPA Lastenheft][freeipa-lh], [Rule Editor Lastenheft][editor-lh],
  [Personio][personio-lh], [HR WORKS][hrworks-lh], [P&I LOGA][loga-lh],
  [Frappe HR][frappehr-lh], [Sage HR][sage-lh] (jeweilige Quelladapter-Lastenhefte).
- [IDA Compliance Architektur][ida-arch], [projektübergreifende Gap-Analyse][ida-gap],
  [Zero-Trust-Control-Mapping][ida-zt], [gemeinsames Abnahmeprofil][ida-acceptance],
  [Verantwortungsabgrenzung][ida-responsibility].
- [NIST SP 800-207 – Zero Trust Architecture][nist-207],
  [NIST SP 800-207A – Cloud-native Access Control][nist-207a],
  [NIST SP 1800-35 – Implementing a Zero Trust Architecture][nist-1800-35].

[ida]: https://github.com/ida-open
[iam-lh]: https://github.com/ida-open/open-iam/blob/main/spec/lastenheft.md
[net-lh]: https://github.com/ida-open/open-net/blob/main/spec/lastenheft.md
[pam-lh]: https://github.com/ida-open/open-pam/blob/main/spec/lastenheft.md
[cr-prov]: https://github.com/ida-open/open-iam/blob/main/docs/plan/cr/CR-fachdomaenenunabhaengige-provisionierung.md
[cr-sec]: https://github.com/ida-open/open-iam/blob/main/docs/plan/cr/CR-kryptografische-identitaetsnachweise.md
[cr-pdp]: https://github.com/ida-open/open-iam/blob/main/docs/plan/cr/CR-dynamische-blf-policy.md
[iam-threat]: https://github.com/ida-open/open-iam/blob/main/docs/plan/adr/0011-threat-modeling-und-security-architecture.md
[iam-target]: https://github.com/ida-open/open-iam/blob/main/docs/user/betrieb-rechte-im-ziel.md
[freeipa-lh]: https://github.com/ida-open/open-iam-freeipa/blob/main/spec/lastenheft.md
[editor-lh]: https://github.com/ida-open/open-iam-rule-editor/blob/main/spec/lastenheft.md
[personio-lh]: https://github.com/ida-open/open-iam-personio/blob/main/spec/lastenheft.md
[hrworks-lh]: https://github.com/ida-open/open-iam-hrworks/blob/main/spec/lastenheft.md
[loga-lh]: https://github.com/ida-open/open-iam-loga/blob/main/spec/lastenheft.md
[frappehr-lh]: https://github.com/ida-open/open-iam-frappehr/blob/main/spec/lastenheft.md
[sage-lh]: https://github.com/ida-open/open-iam-sage-hr/blob/main/spec/lastenheft.md
[ida-arch]: https://github.com/ida-open/ida-compliance/blob/main/architecture.md
[ida-gap]: https://github.com/ida-open/ida-compliance/blob/main/gap-analysis.md
[ida-zt]: https://github.com/ida-open/ida-compliance/blob/main/controls/zero-trust.md
[ida-acceptance]: https://github.com/ida-open/ida-compliance/blob/main/evidence/acceptance-profile.md
[ida-responsibility]: https://github.com/ida-open/ida-compliance/blob/main/shared-responsibility.md
[ida-backlog]: https://github.com/ida-open/ida-compliance/blob/main/plan/backlog.md
[nist-207]: https://doi.org/10.6028/NIST.SP.800-207
[nist-207a]: https://doi.org/10.6028/NIST.SP.800-207A
[nist-1800-35]: https://csrc.nist.gov/pubs/sp/1800/35/final

### 7.6 Qualifizierte Vertrags- und Nachweiszuordnung

Diese Arbeitsbaseline macht die Zuordnung aller eigenen Anforderungskennungen zu den einschlägigen
kanonischen Fachverträgen prüfbar. Die Kürzel IAM, NET und PAM bezeichnen ihre jeweiligen verlinkten
Lastenhefte, FA/QA/RB jeweils deren LH-Kennung. PROV, SEC und PDP bezeichnen die drei verlinkten,
noch vorgeschlagenen BLF-CRs, nicht bereits angenommene Anforderungen. FreeIPA, Rule Editor und
HR-Adapter bezeichnen die in Abschnitt 7.5 aufgeführten jeweiligen Quell-/Zielverträge. AT-xx ergänzt
das Präfix ZTR- und verweist auf Abschnitt 7.1. Native Anforderungen sind nur in ihren kanonischen
Quellen normativ. Die Zuordnung ist kein Ersatz für die Detail- und Statusfestlegung öffentlicher Ports.

- **Ü**: Übernahme beziehungsweise Wahrung eines nativen Vertrags, keine eigene Definition.
- **P**: zusätzlich im Referenzprofil nachzuweisende integrierte Wirkung oder Profilgrenze.
- **O**: relevante noch offene Vertrags-/Verfügbarkeitsvoraussetzung; tatsächliche Verfügbarkeit
  wird anhand Abschnitt 7.3 geprüft. Alle CR-abhängigen Profile bleiben bis zur Annahme,
  Implementierung und Verfügbarkeit ihrer Pflichtfähigkeiten offen, auch wenn nicht jede
  Tabellenzeile ausdrücklich O trägt.

| ZTR-LH   | Kanonischer Vertragsbezug / Prüfgrundlage                                                                       | Beziehung | Primäre Abnahmefälle                                          |
| -------- | --------------------------------------------------------------------------------------------------------------- | --------- | ------------------------------------------------------------- |
| LH-FA-01 | NET FA-12/13; PAM FA-18/19; PROV/SEC/PDP; Rule Editor FA-16/17, RB-02                                           | Ü/P/O     | AT-01, AT-06, AT-15                                           |
| LH-FA-02 | IAM FA-24/36/49; NET FA-01; PAM FA-01                                                                           | Ü/P       | AT-01, AT-02, AT-03, AT-10, AT-17                             |
| LH-FA-03 | NET FA-01/07/09; PAM FA-05/14                                                                                   | P         | AT-03, AT-10, AT-12, AT-16, AT-17                             |
| LH-FA-04 | IAM FA-06 k), FA-39/40/49/50; NET FA-04; PAM FA-03; PDP fachdomänenunabhängige Entscheidung b), f)              | Ü/P/O     | AT-01, AT-03, AT-04                                           |
| LH-FA-05 | IAM FA-32/37/41/42/48/49 b); NET FA-04; PAM FA-15                                                               | Ü/P       | AT-04, AT-05, AT-17                                           |
| LH-FA-06 | IAM FA-24/36; SEC Nachweisprofile                                                                               | Ü/P/O     | AT-02                                                         |
| LH-FA-07 | PDP Trust-Infrastruktur, Neubewertung k); SEC Attestierungsbindung                                              | Ü/P/O     | AT-02, AT-05, AT-06, AT-08                                    |
| LH-FA-08 | SEC Trust Anchor, Widerruf und Wiederanlauf                                                                     | Ü/P/O     | AT-02, AT-05, AT-06, AT-08, AT-13                             |
| LH-FA-09 | IAM FA-50 f), FA-51; PDP Entscheidung und Neubewertung; SEC                                                     | Ü/P/O     | AT-01, AT-03, AT-04, AT-06, AT-16, AT-17                      |
| LH-FA-10 | PAM FA-04/05/08, QA-05; PDP Auflagen d), e), Neubewertung c), h), i); SEC Trust g)                              | Ü/P/O     | AT-01, AT-05, AT-06, AT-11                                    |
| LH-FA-11 | PAM FA-19; NET FA-05/07/12; PDP PEP-Vertrag, Neubewertung a), e), h), i)                                        | Ü/P/O     | AT-01, AT-03, AT-05, AT-06, AT-07, AT-16, AT-17               |
| LH-FA-12 | PROV 3 c)–j); NET FA-05/06; PAM FA-06–08/10/12/14                                                               | Ü/P/O     | AT-01, AT-07, AT-08, AT-10, AT-11, AT-12, AT-16               |
| LH-FA-13 | NET FA-07; PAM FA-05/08/10; PDP Neubewertung                                                                    | Ü/P/O     | AT-01, AT-03, AT-05, AT-06, AT-10, AT-11, AT-12, AT-16, AT-17 |
| LH-FA-14 | IAM FA-37 b), FA-50 f); NET FA-04; PAM FA-10; PDP Neubewertung                                                  | Ü/P/O     | AT-04, AT-05, AT-06, AT-08, AT-11, AT-16, AT-17               |
| LH-FA-15 | PAM FA-10/16; NET FA-10; PDP Neubewertung                                                                       | Ü/P/O     | AT-05, AT-06, AT-07, AT-09, AT-13                             |
| LH-FA-16 | NET FA-08/09; PAM FA-13/14; PROV 3 h), i)                                                                       | Ü/P       | AT-04, AT-07, AT-12                                           |
| LH-FA-17 | IAM FA-02/09/14/24 d), g), h), FA-32/42/48, QA-08; SEC Trust c), h); PDP Neubewertung f), j); PROV 3 j); IDA-16 | Ü/P/O     | AT-08, AT-13                                                  |
| LH-FA-18 | PAM FA-09; PDP Neubewertung k); IAM FA-37/50                                                                    | P         | AT-06, AT-09                                                  |
| LH-FA-19 | IAM FA-05 e), n), FA-30, Betriebsleitfaden Zielrechte; NET FA-07; PAM FA-05/08/10                               | P         | AT-10, AT-13                                                  |
| LH-FA-20 | PAM FA-04–10; FreeIPA FA-06/11–14, QA-05 und Ausschlüsse                                                        | P         | AT-11                                                         |
| LH-FA-21 | NET FA-02/05/07/13, RB-04                                                                                       | P         | AT-12                                                         |
| LH-FA-22 | IAM FA-13/15, QA-12/13; NET QA-02; PDP/SEC                                                                      | Ü/P/O     | AT-13                                                         |
| LH-FA-23 | IAM FA-28–31/44 und QA-29; NET/PAM Adapterverträge                                                              | P         | AT-16, AT-17                                                  |
| LH-FA-24 | PROV 3 i); NET FA-13; PAM FA-18; IAM QA-20; HR-Adapter FA-08–10; FreeIPA und Rule Editor                        | Ü/P/O     | AT-03, AT-04, AT-07, AT-10, AT-11, AT-15, AT-16, AT-17        |
| LH-FA-25 | IAM FA-06/33, QA-13 e), RB-12; NET FA-10; PAM FA-16; NET/PAM QA-09                                              | Ü/P       | AT-05, AT-08, AT-09, AT-14, AT-15                             |
| LH-FA-26 | IAM FA-22/23, QA-21/22; ida-compliance Abnahmeprofil                                                            | Ü/P/O     | AT-01, AT-15                                                  |
| LH-QA-01 | IAM QA-01; NET QA-01; PAM QA-01; Rule Editor                                                                    | Ü/P       | AT-03                                                         |
| LH-QA-02 | IAM FA-36, QA-07/23; NET QA-02; PAM QA-02/03                                                                    | P         | AT-03, AT-10, AT-13                                           |
| LH-QA-03 | IAM FA-13/15, QA-12/13, ADR-0011                                                                                | P         | AT-13                                                         |
| LH-QA-04 | IAM QA-02/08; NET QA-03; PAM QA-04/05; PDP/PROV                                                                 | Ü/P/O     | AT-06, AT-11, AT-15                                           |
| LH-QA-05 | NET QA-08, PAM QA-05/10; PDP/SEC Qualitätsanforderungen                                                         | P         | AT-06, AT-11, AT-15                                           |
| LH-QA-06 | IAM QA-03; NET QA-06; PAM QA-09                                                                                 | Ü/P       | AT-14                                                         |
| LH-QA-07 | NET QA-07, PAM QA-08, IAM QA-21/29                                                                              | P         | AT-15                                                         |
| LH-QA-08 | IAM FA-02/09/24/32, QA-08; NET FA-11; PAM FA-17; PROV/SEC/PDP; IDA-16                                           | Ü/P/O     | AT-08, AT-14                                                  |
| LH-QA-09 | IAM FA-06/33, QA-13 e), RB-12; NET QA-09; PAM QA-03/09                                                          | Ü/P       | AT-14                                                         |
| LH-QA-10 | IAM FA-16–19/21 und QA-16–20; NET QA-05; PAM QA-07                                                              | Ü/P       | AT-15                                                         |
| LH-QA-11 | Dokumentierte Verträge und unabhängige Konformitätsprüfungen                                                    | P         | AT-14, AT-15                                                  |
| LH-RB-01 | IAM RB-01, NET RB-01, PAM RB-01                                                                                 | Ü/P       | AT-15                                                         |
| LH-RB-02 | PROV/SEC/PDP und NET/PAM BLF-Voraussetzung                                                                      | Ü/P/O     | AT-01, AT-15                                                  |
| LH-RB-03 | IAM FA-05/30; NET FA-13/RB-04; PAM FA-18                                                                        | P         | AT-11, AT-15                                                  |
| LH-RB-04 | ida-compliance Architektur, Gap-Analyse, gemeinsames Abnahmeprofil und Verantwortungsabgrenzung                 | Ü/P       | AT-15                                                         |
| LH-RB-05 | ida-compliance Verantwortungsabgrenzung; IAM RB-12 und QA-13 e)                                                 | Ü/P       | AT-14, AT-15                                                  |
| LH-RB-06 | Reproduzierbare Integration und autorisierter Lab-Scope                                                         | P         | AT-08, AT-15                                                  |

Die maschinenlesbare Matrix der Spezifikation wird aus dieser Zuordnung abgeleitet und um eindeutige
Revisionen, konkrete Ports, Verantwortliche, Kontrollreferenzen aus Abschnitt 7.2, ausführbare
Prüffallkennungen und tatsächliche Evidenz erweitert. Nicht enthaltene fachliche Einzelanforderungen
bleiben von dieser Referenzabnahme unberührt. Für jeden Review-Befund ist eine konkrete
Nachschärfung dieser Fassung in Abschnitt 8.1 verzeichnet.

#### Dokumentenbaseline des Reviews

Die folgenden Git-Blob-SHAs identifizieren die im Review vom 2026-12-16 tatsächlich gelesenen
Dokumentinhalte. Sie sind keine Commit-IDs. Sie belegen den Prüfstand der Überarbeitung, nicht die
Annahme des jeweiligen Entwurfs. Vor fachlicher Annahme ist eine gemeinsame reproduzierbare
Commit-Baseline einschließlich Statusentscheidungen und ggf. aktualisierter Vertragsverweise
festzulegen (ZTR-OD-06). Die Main-Branch-Links in Abschnitt 7.5 sind Lesereferenzen.

| Quelle                                         | Git-Blob-SHA (Reviewstand)                 |
| ---------------------------------------------- | ------------------------------------------ |
| [Open IAM Lastenheft][iam-lh]                  | `bcac79c6e74407d55551af8aa0a1cd8dbe804182` |
| [Open NET Lastenheft][net-lh]                  | `ce841ebe3a574edc188a21aaebe743b8afed6db9` |
| [Open PAM Lastenheft][pam-lh]                  | `9cb586d2afa8745e8e1c3dce6a73888dba44f5bd` |
| [BLF-CR PROV][cr-prov]                         | `eacf97d4c255347123ad76fc03bb37770ba53ab9` |
| [BLF-CR SEC][cr-sec]                           | `bc50bceda6bf81fb9003a8d7742389eb84581a24` |
| [BLF-CR PDP][cr-pdp]                           | `4761924570c6e0b231feed983f56b3bb6d809409` |
| [IAM-Betriebsleitfaden Zielrechte][iam-target] | `ab4fdf9938cdc7035d054af5861b4350dae24179` |
| [FreeIPA][freeipa-lh]                          | `f41cc956131c45286182a0a7df5b107a8c3b55af` |
| [Rule Editor][editor-lh]                       | `a7599ef59c072c30d2a81f3a8ec271135e420a95` |
| [Personio][personio-lh]                        | `4892ea9d9f2b2431b91df540e9ef5d9691053045` |
| [HR WORKS][hrworks-lh]                         | `560ad27464865484f1ab272c4f8f1bbf6ca3a029` |
| [P&I LOGA][loga-lh]                            | `ecca2d9ab83f989efed0ac999436c2e145ef2d5a` |
| [Frappe HR][frappehr-lh]                       | `35ead9b583d94f7bc225eda9746b370fd5428bcd` |
| [Sage HR][sage-lh]                             | `cdf939775ca34dbc439d2b44c9301a75075e5f19` |
| [Architektur][ida-arch]                        | `b9547d4462398a147408859a4e8fabea139ee99d` |
| [Gap-Analyse][ida-gap]                         | `3cfb28dfa00ac27c7c103b2748e3abd3634d2374` |
| [Abnahmeprofil][ida-acceptance]                | `0d1d8d6dc62c56a8cb072f61944284ccdf83c07f` |
| [Verantwortungsabgrenzung][ida-responsibility] | `52016707f0552f89e94cd72d5a6cc7d08c529710` |
| [Backlog][ida-backlog]                         | `4959344305123d3b16b5f487d5cc4a62888c9c3a` |

## 8. Historie

| Version | Datum      | Änderung                                                                                                                                                         | Freigabe |
| ------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| 0.1.0   | 2026-12-16 | Erstentwurf der Referenzkomposition und projektübergreifenden Abnahmeprofile.                                                                                    | Offen    |
| 0.1.1   | 2026-12-16 | Alle 17 Review-Befunde auf Anforderungsebene bearbeitet; Kontrollverantwortung ida-compliance, Vertragsgrenzen, Abnahmekriterien, Rückverfolgbarkeit präzisiert. | Offen    |

### 8.1 Bearbeitungsnachweis des Reviews zu 0.1.0

Die folgende Tabelle ist ein Änderungsindex zu den 17 Findings des Reviews, kein neues
Compliance-Gap-Register. Alle Findings sind in diesem Entwurf auf Dokumentebene adressiert.
Damit sind weder die unabhängige Prüfung und formale Schließung eines Findings noch die
Annahme der CRs, eine Implementierung oder ein ausgeführter Labornachweis erklärt.
Offene Vertragsvoraussetzungen und Auftraggeberentscheidungen (Abschnitt 7.4) bleiben sichtbar.

| Review-Finding | Betroffene Stellen (Auszug)             | Überarbeitung                                                                                                           |
| -------------- | --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| ZTR-R-01       | LH-FA-17, LH-QA-08; AT-08               | Unabhängige Wiederanlaufsperre auch für erlaubende Worker; Rückfall von Principal, Sperre und Policy.                   |
| ZTR-R-02       | LH-FA-14/15, LH-QA-04; AT-05            | Native Mandantensperre bleibt erhalten; unabhängige Schutzwirkung und offene IAM-Entzüge.                               |
| ZTR-R-03       | LH-FA-09/14; AT-06                      | Aktuelle Entscheidungsgrundlagen trotz verzögerter IAM-Attributneuberechnung.                                           |
| ZTR-R-04       | LH-FA-02/04/09/11; AT-03                | Kombinierte Zugriffswirkung und Konkurrenz; Personengleichheit und Alternativports.                                     |
| ZTR-R-05       | LH-FA-05; AT-04                         | Aktive Dienstidentität bei Owner-Wegfall von externer Policy-Wirkung getrennt.                                          |
| ZTR-R-06       | LH-FA-05/14/17; AT-04/08                | Rezertifizierung, Sicherheitssperre, Ablauf und native Entzüge getrennt.                                                |
| ZTR-R-07       | LH-FA-07/15/17/22; AT-06                | Minimal autorisierte zirkelfreie Bootstrap- und Schutzpfade.                                                            |
| ZTR-R-08       | LH-FA-10, LH-QA-04/05; AT-11            | Absolute Hard Expiry auch bei Ausfall und kurz vor Fristende ausgestelltem Credential.                                  |
| ZTR-R-09       | LH-FA-12/16/17; AT-07                   | Session/Lease nicht als wiederherzustellender Sollzustand; Rotation gesondert.                                          |
| ZTR-R-10       | LH-FA-19/22, LH-QA-02; AT-10/13         | Fachscope gegen tatsächliche RBAC-Rechte abgrenzen; Namenswiederverwendung und technische Isolation.                    |
| ZTR-R-11       | LH-FA-20/24; AT-11/17                   | FreeIPA- und lesende HR-Adapterrollen; Quellfehler- und Sitzungsnachweis bei beanspruchtem Pfad.                        |
| ZTR-R-12       | LH-FA-25, LH-QA-08/09, LH-RB-05; AT-14  | Native IAM-Audit-, Datenschutz-, Aufbewahrungs- und Restore-Vorgaben erhalten.                                          |
| ZTR-R-13       | LH-FA-11/14/15; AT-06                   | Bereitmeldung bei Teilfreigabe-Entzug zurücknehmen; alte Bestätigung ignorieren.                                        |
| ZTR-R-14       | LH-FA-01/24/26, LH-RB-02/03; 7.3; AT-15 | Capability- und Freigabematrix; fehlende Verträge blockierend, unabhängige Framework-Releases.                          |
| ZTR-R-15       | LH-QA-11; 7.1/7.6; AT-15                | Alle 43 Anforderungen auf kanonische Verträge und Abnahmefälle abgebildet; maschinenlesbare Umsetzung Liefergegenstand. |
| ZTR-R-16       | 1.2; 7.4 ZTR-OD-01                      | REF-CORE zuerst, REF-HARDENED separat nachweisen; Gesamtpflichtumfang vorgeschlagen, Veröffentlichung offen.            |
| ZTR-R-17       | 1, 1.3, 3, 7.2/7.6; LH-RB-04            | Kanonisches Kontrollmodell bei ida-compliance; native Mechanismen referenzieren statt neu definieren.                   |

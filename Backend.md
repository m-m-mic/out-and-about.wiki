Um Zeit bei der Implementierung zu sparen basiert unser Backend zum Großteil auf dem Code, welchen wir für unsere Webanwendung im Projektmodul Web geschrieben haben. Es handelt sich dabei um ein node.js Backend welches express verwendet, um REST-Schnittstellen zu definieren. Als Datenbank dient ein MongoDB-Cluster, welches im Code mit dem mongoose-Package angesprochen wird.

## Struktur

Unser express-Webservice wird in der `index.ts` ausgeführt. Express stellt dabei eine Verbindung zu der mongoDB-Datenbank her und horcht dann auf Port 3034. Außerdem werden die drei Routen importiert (accountRoutes, activityRoutes & categoryRoutes) und ein 'public'-Ordner definiert, in welchen sich assets befinden.

In der `interfaces.ts` sind wichtige TypeScript Datentypen definiert, welche vom Backend verwendet werden.

## Routes

In `src/routes` befinden sich alle REST-Schnittstellen, über welche das Frontend mit dem Backend kommuniziert.

### accountRoutes

#### POST - `/account/check-email`

Überprüft ob die vom Nutzer angegebene E-Mail bereits in der Datenbank vorhanden ist.

#### POST - `/account/register`

Registriert bei Übergabe eines validen Account-Objekts einen neuen Account und sendet Account-ID und Authorisation Token zurück.

#### POST - `/account/login`

Wenn richtiges Passwort und E-Mail übergeben wurde gibt der Request die passende Account-ID und den Authorisation Token zurück.

#### GET - `/account/info`

Gibt Accountdaten des Accounts zurück, welcher den Request gesendet hat. ID, Passwort und `saved_activities` des Accounts werden dabei nicht übergeben. Die `planned_activities` des Accounts werden absteigend nach Datum sortiert.

#### POST - `/account/activities`

Gibt erstellte und angemeldete Aktivitäten des Nutzers zurück und sortiert sie dabei nach Distanz vom Nutzer anhand von dessen Standort. Außerdem wird die Distanz in Metern für jede Aktivität mitgegeben, damit diese nicht vom Frontend berechnet werden muss.

#### PATCH - `/account/info`

Aktualisiert die Accountdaten des Nutzers, sofern ein valides Datenobjekt übergeben wurde. Die aktualisierten Accountdaten werden zurückgegeben.

___

### activityRoutes

#### POST - `/activity/`

Wenn ein valides Datenobjekt übergeben wurde, wird eine neue Aktivität erstellt und in die `planned_activity` Liste des Erstellers geschrieben. Die neue Aktivität wird zurückgegeben.

#### GET - `/activity/:activityId`

Gibt die Informationen der Aktivität mit der passenden `activityId` zurück. 

#### GET - `/activity/:activityId/participants`

Gibt die Liste an Teilnehmern der angefragten Aktivität zurück.

#### PATCH - `/activity/:activityId`

Aktualisiert die angefragte Aktivität, sofern ein valides Datenobjekt übergeben wurde. Die aktualisierten Aktivitätsdaten werden dann zurückgegeben.

#### PATCH - `/activity/:activityId/save`

Dieser Request überprüft, ob der Nutzer sich bereits für die angefragte Aktivität angemeldet hat. Wenn ja, wird er von dieser abgemeldet, sonst wird er für diese angemeldet. Eine Anmeldung wird jedoch verhindert, wenn die Länge der Teilnehmerliste die Anzahl an erlaubten Teilnehmern erreicht hat.

#### DELETE - `/activity/:activityId`

Löscht die angefragte Aktivität und entfernt sie aus allen `planned_activities` und `saved_activities` Listen der Accounts.

#### POST - `/search/:query`

Durchsucht alle aktiven (d.h. alle Aktivitäten, dessen `date` nicht in der Vergangenheit liegt) Aktivitäten anhand des Suchbegriffs, welcher übergeben wurde. Im Body des Requests muss dabei ein Standort übergeben werden, nach welchen die Ergebnisse sortiert werden.

Außerdem hat der Request drei weitere Parameter, `page`, `limit` und `preferences`. `page` gibt an welche der Seite der Suchergebnisse übergeben werden sollen, `limit` wie viele Ergebnisse die Seite haben soll. `preferences` gibt vor, ob die Ergebnisse anhand von den Präferenzen des Nutzers gefiltert werden sollen oder nicht.

Zurück gegeben werden die Suchergebnisse als Liste und ob es sich bei dem Ergebnis um die letzte Seite für den Suchbegriff handelt.

#### POST - `/recommendations`

Identisch zu `/search/:query`, nur dass nicht nach einem Suchbegriff gefiltert wird. Stattdessen werden alle Aktivitäten in der Nähe des Nutzers übergeben.

#### POST - `/landing-page`

Gibt acht zufällig ausgewählte Aktivitäten zurück.

___

### categoryRoutes

#### POST - `/category`

Erstellt eine neue Kategorie, wenn ein valides Datenobjekt übergeben wurde. Dieser Request existiert nur für Testzwecke und wird nie vom Frontend angefragt

#### GET - `/category`

Gibt alle verfügbaren Kategorien zurück.

#### GET - `/category/:categoryId`

Gibt die angefragte Kategorie zurück.

## Models

Damit MongoDB weiß, wie die Datenobjekte für Accounts, Aktivitäten und Kategorien strukturiert sind haben wir für diese mongoose-Models in `src/models` erstellt. Diese Models definieren alle Attribute eines Datenobjekts und dessen Datentypen. So können wir sicherstellen, dass nur valide Objekte in der Datenbank gespeichert werden.

## Middleware

Sämtliche REST-Schnittstellen, welche nur von angemeldeten Nutzern verwendet werden sollen, nutzen die `authenticateJWT`-Middleware. Diese Middleware überprüft den im Request-Header mitgeschickten Authentication-Token. Wenn die Authentifizierung erfolgreich ist, wird der Request fortgesetzt. Außerdem werden die aus dem Token ausgelesenen Accountdaten (Account-ID und Password) an den Hauptrequest übergeben. Schlägt die Authenifizierung fehl, wird der Request abgebrochen und ein 403 bzw. 401 Status zurückgegeben.


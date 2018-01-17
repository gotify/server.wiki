Einloggen mit User/PW im Web Client
Tokens generieren für alle Clients

REST API:
- Basic Auth, um Token zu generieren
- Tokens haben unterschiedliche Rechte
 - Create (auf Server bzw. Nextcloud) kann nur neue Notifications hinzufügen
 - Alles (App + Web Client)
- 15 Zeichen

Message Daten:
    Token string
    Message string
    Title string
    Priority int: Unterschiedliches Verhalten (Vibrieren etc.) auf dem Handy

Token Daten:
    Name string Anzeige in der Übersicht
    DefaultTitle string Überschrift
    Description string 
    Icon string 
    Permissions []string

- Kommunikation passiert per Websocket zwischen Client und REST API
- Android App target v5
- 
# Konfiguration
* [Chipwerte](#chipwerte)
* [Infotext](#infotext)
* [Offline-Nachricht des Servers](#offline-nachricht-des-servers)
* [Server-Adresse](#server-adresse)

## Chipwerte
**Datei:** *account.html*  
Die Chipwerte werden direkt in der *account.html* Datei angepasst.  
`body > #chipvaluecontainer > .chipcontainer > svg > text`

## Infotext
**Datei:** *account.html*  
Eine Getränkekarte/eine Aufzählung/ein beliebiger Text/o. Ä. kann einfach in der *account.html* Datei hinzugefügt werden.  
`body > #feedbackcontainer > .textcontainer`

In der *load_page.js* ist auch ein Button zum Kopieren von Inhalten (`#copyButton`) vorgesehen. Dieser ist, wenn er nicht verwendet wird, auskommentiert.

## Offline-Nachricht des Servers
**Datei:** *load_page.js*  
Die Offline-Nachricht, die angezeigt wird, wenn der cashnet server offline ist, kann über das `messageConfig` Objekt in der *load_page.js* Datei angepasst werden. Der anzuzeigende Text steht dabei in `messageConfig.text`.

Das Datum und der Countdown werden, falls `messageConfig.showDate` bzw. `messageConfig.showCountdown` aktiviert ist, einfach an den Text angehängt und nutzen dabei das Datum, das unter `messageConfig.nextDate` konfiguriert ist.

## Server-Adresse
**Datei:** *load_page.js*  
Die Server-Adresse für die cashnet api Anfrage wird direkt in der `fetch` Funktion gesetzt und kann hier angepasst werden.
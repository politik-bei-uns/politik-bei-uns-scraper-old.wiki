**ris-scraper wird über die Kommandozeile ausgeführt. Hier wird ausführlich erklärt, wie das Programm aufgerufen werden kann und was die verschiedenen Optionen bewirken.**

### Vorbedingung 1: Arbeitsverzeichnis = Hauptverzeichnis

Für alle Aufrufe **müssen** wir uns als aufrufender Benutzer **im Hauptverzeichnis** von ris-scraper befinden. Das ist das Verzeichnis, in dem die Datei `README.md`, `main.py` und `config.py` zu finden sind.

### Vorbedingung 2: Richtige Python-Umgebung gestartet?

Wer - wie in der [Installationsanleitung](Installation/) empfohlen - eine virtualenv Umgebung für ris-scraper eingerichtet hat, muss diese zunächst starten, bevor er/sie die nachstehenden Kommandos ausführen kann.

Angenommen, Deine virtuelle Python-Umgebung ist im Ordner `venv` angelegt, dann lautet der Befehl zum Aktivieren dieser Umgebung:

````bash
$ source venv/bin/activate
````

_Konvention: Das Dollar-Zeichen vor einer Befehlszeile gilt innerhalb dieser Anleitung nicht als Teil des Befehlsaufrufs._

### Vorbedingung 3: Konfiguration ist angelegt

Du hast die Datei `config_example.py` zu `config.py` kopiert und diese Datei nach bestem Wissen und Gewissen angepasst? Die erweiterte Konfiguration befindet sich in der MongoDB? Gut.

## Erster Test

Wenn alle Voraussetzungen erfüllt sind, solltest Du den folgenden Aufruf ausprobieren können:

````bash
$ python main.py
````

(_Was tun, wenn hier ein Modul namens `mechanize` vermisst wird?!_)

Hier sollte, wenn alles in Ordnung ist, eine Liste aller Parameter ausgegeben werden.

Um wenigstens ein kleines bisschen Rückmeldung zu bekommen, kannst Du den `--interactive DEBUG` Parameter hinzufügen. Wichtig: Alle Parameter, die hier erläutert werden, müssen _hinter_ dem Dateinamen `main.py` stehen. Außerdem benötigen wir eine Body ID - um scrapen zu können, müssen wir ja einen Body bestimmen, dessen Inhalte wir scrapen wollen. Nehmen wir mal an, Mannheim hat die Body ID 549c97e11ae6a013c2526808:

````bash
$ python main.py --interactive DEBUG --bodyid 549c97e11ae6a013c2526808 
````

Mit der interactive-Option kann man steuern, welchen Grad an Informationen man auf der Kommandozeile haben will. Ohne interactive-Option sehen wir am Terminal nichts (außer der Scraper bricht aufgrund eines nicht abgefangenen Fehlers ab).

ris-scraper erzeugt, wie Du durch Bearbeiten der Konfigurationsdatei schon gelernt hast, auch eine Logdatei. Darin bekommst Du, abhängig von dem in der Konfiguration eingestellten Loglevel, ausführlichere Infos.

Aber gehen wir mal davon aus, dass alles stimmt, und machen wir weiter.

## Scrapen einer bestimmten Vorlage

Wir wagen uns weiter vor. Angenommen, wir wollen eine bestimmte Vorlage aus dem Mannheimer Ratsinformationssystem scrapen. Dafür haben wir `http://buergerinfo.mannheim.de/buergerinfo/` als base_url in die Konfiguration eingetragen und uns die dazugehörige Body ID 549c97e11ae6a013c2526808 kopiert.

Eine bestimmte Vorlage im Mannheimer System hat die URL `http://buergerinfo.mannheim.de/buergerinfo/vo0050.asp?__kvonr=207157&voselect=6080`. Damit probieren wir nun, ob wir tatsächlich bekommen, was wir wollen. Wir übergeben diese mit der Option `--paperurl`. Damit der Befehl an der Kommandozeile korrekt ausgeführt werden kann, verwenden wir Anführungszeichen, denn die URL enthält das zeichen `&`, das sonst an der Kommandozeile eine bestimmte Funktion hat.

````bash
$ python main.py --interactive DEBUG --bodyid 549c97e11ae6a013c2526808 --paperurl "http://buergerinfo.mannheim.de/buergerinfo/vo0050.asp?__kvonr=207157&voselect=6080"
````

Wenn alles stimmt, bekommen wir eine Ausgabe ähnlich wie diese hier:

````bash
Getting file 'V189_2013_V189_2013'
Getting file 'V189_2013_Anlagen_V189_2013'
Getting file 'V189_2013_Beschlussempfehlung_AUT_V189_2013'
New file version stored with _id 517eb90ec9791e8c06ef1800
File V189_2013_V189_2013 inserted with _id 517eb90ec9791e8c06ef1803
New file version stored with _id 517eb90ec9791e8c06ef1804
File V189_2013_Anlagen_V189_2013 inserted with _id 517eb90ec9791e8c06ef182b
New file version stored with _id 517eb90ec9791e8c06ef182c
File V189_2013_Beschlussempfehlung_AUT_V189_2013 inserted with _id 517eb90ec9791e8c06ef182e
Paper 517eb90ec9791e8c06ef182f inserted as new
Paper 207157 stored with _id 517eb90ec9791e8c06ef182f
````

Das sagt uns, dass mehrere Dateianhänge (files) und eine Vorlage (paper) in der Datenbank gespeichert wurden. Die `_id` steht für den Schlüssel, mit dem diese in der Datenbank identifiziert werden.

Für den Aufruf mit der Vorlagen-URL gibt es übrigens auch eine kürzere Schreibweise. Um die Vorlage im Ratsinformationssystem zu identifizieren, steht in der URL der Parameter `__kvonr`, der Wert des Parameters ist `207157`. Verwenden wir statt `--paperurl` die Option `--paperid`, können wir einfach nur diesen Wert als Parameter übergeben.

````bash
$ python main.py --interactive DEBUG --bodyid 549c97e11ae6a013c2526808 --paperid 207157
````

Beide Aufrufe würden - erstmalig ausgeführt - das gleiche Ergebnis bringen. Nun, da wir die Vorlage mit der Nummer 207157 aber schon gescrapet haben, wird beim Aufruf folgendes ausgegeben:

````bash
Getting file 'V189_2013_V189_2013'
Getting file 'V189_2013_Anlagen_V189_2013'
Getting file 'V189_2013_Beschlussempfehlung_AUT_V189_2013'
File V189_2013_V189_2013 is already in database with _id 517eb90ec9791e8c06ef1803
File V189_2013_Anlagen_V189_2013 is already in database with _id 517eb90ec9791e8c06ef182b
File V189_2013_Beschlussempfehlung_AUT_V189_2013 is already in database with _id 517eb90ec9791e8c06ef182e
Paper 517eb90ec9791e8c06ef182f updated
````

ris-scraper merkt also, dass die Inhalte schon in der Datenbank sind. In diesem Fall werden übrigens die vorhandenen mit den neu gescrapten Inhalten verglichen. Dateien werden nur ausgetauscht, wenn sich der Inhalt geändert hat.

## Blick in die Datenbank

Was haben wir nun in der Datenbank? Wir gucken uns das über die MongoDB-Konsole in einem neuen Terminal-Fenster an.

Die MongoDB Konsole starten wir mit diesem Befehl (vorausgesetzt, MongoDB läuft auf `localhost` - wovon wir hier mal ausgehen):

````bash
$ mongo
````

In der Mongo-Konsole wechseln wir in unsere ris-scraper Datenbank. Wir gehen hier davon aus, dass Du in Deiner Konfiguration die Einstellung `DB_NAME = 'ris'` belassen hast. Falls das nicht so ist, verwende hier den entsprechenden Datenbank-Namen.

````mongo
> use ris;
switched to db ris
````

Hier ist ein Überblick aller collections in der Datenbank:

````mongo
> show collections;
agendaitem
body
config
consultation
file
fs.chunks
fs.files
locations
meeting
membership
organization
paper
person
queue
region
system.indexes
````

Wie viele Vorlagen haben wir denn schon?

````mongo
> db.paper.find().count();
1
````

Aha, genau eine. Und wie sieht die genau aus? _TODO: Ausgabe an OParl anpassen_

````mongo
> db.paper.findOne();
{
	"_id" : ObjectId("517eb90ec9791e8c06ef182f"),
	"attachments" : [
		DBRef("attachments", ObjectId("517eb90ec9791e8c06ef1803")),
		DBRef("attachments", ObjectId("517eb90ec9791e8c06ef182b")),
		DBRef("attachments", ObjectId("517eb90ec9791e8c06ef182e"))
	],
	"date" : ISODate("2013-04-02T00:00:00Z"),
	"identifier" : "V189/2013",
	"last_modified" : ISODate("2013-04-29T18:20:16.014Z"),
	"numeric_id" : 207157,
	"original_url" : "http://buergerinfo.mannheim.de/buergerinfo/vo0050.asp?__kvonr=207157",
	"rs" : "082220000000",
	"subject" : "Konversion und Freiraumentwicklung in Mannheim",
	"title" : "Konversion und Freiraumentwicklung in Mannheim",
	"type" : "Beschlussvorlage"
}
````

Das ist also alles, was wir über diese Vorlage wissen. Wie man sieht, sind drei Dateianhänge (file) darin verlinkt. Wir können in den DBRef-Einträgen sehen, welche IDs die verlinkten Anhänge haben.

*Hinweis:* Die von MongoDB erzeugte ObjectIds sehen bei Dir übrigens in jedem Fall anders aus. Wenn Du beispielhaft die Daten eines Dateianhangs anzeigen möchtest, musst Du eine der tatsächlichen ObjectIds aus Deiner Datenbank verwenden.

So können wir das erste verlinkte File abrufen: _TODO: Ausgabe an OParl anpassen_

````mongo
> db.file.findOne(ObjectId("517eb90ec9791e8c06ef1803"));
{
	"_id" : ObjectId("517eb90ec9791e8c06ef1803"),
	"mimetype" : "application/pdf",
	"sha1" : "520313a7ee8cf904d291eb546f8ba28258505b9c",
	"name" : "V189_2013",
	"rs" : "082220000000",
	"filename" : "V189_2013_V189_2013.pdf",
	"last_modified" : ISODate("2013-04-29T18:21:33.639Z"),
	"file" : DBRef("fs.files", ObjectId("517eb90ec9791e8c06ef1800")),
	"identifier" : "V189_2013_V189_2013",
	"size" : 309184
}
````

Jetzt haben wir uns schon mal vergewissert, dass die Daten auch tatsächlich in der Datenbank ankommen. Und wir wissen, wie wir uns bei Bedarf Dateianhänge und Vorlagen "ansehen" können.

Also, wieder zurück in unser anderes Terminal-Fenster. Weiter mit Scrapen.

## Scrapen einer bestimmten Sitzung

Analog zum Scrapen nur einer bestimmten Vorlage können wir eine bestimmte Sitzung, mit den dazu gehörenden Vorlagen, scrapen. Auch hier gibt es zwei Möglichkeiten für den Aufruf, die beide das gleiche bewirken:

````bash
$ python main.py --interactive DEBUG --bodyid 549c97e11ae6a013c2526808 --meetingurl "http://buergerinfo.mannheim.de/buergerinfo/to0040.asp?__ksinr=6080"
````
und
````bash
$ python main.py --interactive DEBUG --bodyid 549c97e11ae6a013c2526808 --meetingid 6080
````

Wer tatsächlich zuvor wie beschrieben die Vorlage mit der Nummer 207157 gescrapet hat, könnte nun diese Ausgabe erhalten:

````bash
Getting file 'AUT_2013_0236_Sitzung_Gesamteinladung_Druckexemplar_nur_oeffenli'
New file version stored with _id 517ebe4dc9791e8d56421620
File AUT_2013_0236_Sitzung_Gesamteinladung_Druckexemplar_nur_oeffenli inserted with _id 517ebe4dc9791e8d56421622
Paper 517ebe4dc9791e8d56421623 inserted as new
Paper 517ebe4dc9791e8d56421624 inserted as new
Paper 517ebe4dc9791e8d56421625 inserted as new
Paper 517eb90ec9791e8c06ef182f updated
Paper 517ebe4dc9791e8d56421626 inserted as new
Paper 517ebe4dc9791e8d56421627 inserted as new
Paper 517ebe4dc9791e8d56421628 inserted as new
Paper 517ebe4dc9791e8d56421629 inserted as new
Paper 517ebe4dc9791e8d5642162a inserted as new
Paper 517ebe4dc9791e8d5642162b inserted as new
Paper 517ebe4dc9791e8d5642162c inserted as new
Meeting 517ebe4dc9791e8d5642162d inserted as new
````

Es werden also einige weitere Vorlagen und eine Sitzung zur Datenbank hinzugefügt. Nur eine hatten wir schon, denn die Sitzung verweist auf Vorlage 207157, die wir uns vorher schon besorgt haben.

## Gieriges Scrapen mit der Queue

Wer beim letzten Beispiel genau hingesehen hat, hat vielleicht eins bemerkt: Beim Scrapen der Sitzung werden  zwar die Anlagen zur Sitzung und ganze 11 Vorlagen gescrapet, nicht aber die Anhänge zu den Vorlagen.

Das liegt daran, dass ris-scraper ausgehend von einer bestimmten Sitzung immer nur genau einen Schritt "in die Tiefe" geht, also nur zu den direkt verlinkten Vorlagen. Die Anhänge zu den Vorlagen sind in der Sichtweise von ris-scraper aber schon zwei Schritte weiter.

Wir können ris-scraper sagen, dass wir auch die verknüpften Sitzungen und Vorlagen abholen wollen. Hierzu dient die Option `-q` bzw. `--queue`. Es kann übrigens entweder die lange oder kurze Schreibweise verwendet werden, beides tut das selbe. Der Aufruf sieht dann zum Beispiel so aus:

````bash
$ python main.py --interactive DEBUG --bodyid 549c97e11ae6a013c2526808 --meetingid 6080 -q
````

Der Name *Queue* für diese Funktion kommt daher, dass alle verlinkten Vorlagen und Sitzungen in diesem Modus in eine Warteschlange gelegt werden. Diese Warteschlange/Queue wird dann abgearbeitet, und zwar zuerst alle gefundenen Sitzungen und dann alle gefundenen Vorlagen.

## Scrapen aller Sitzungen eines Zeitraums

Für das Scrapen größerer Zeiträume stehen die zwei Kommandozeilen-Parameter `--start` und `--end` zur Verfügung. Damit kann ein Zeitraum von einem Anfangsmonat bis zu einem Endmonat definiert werden, der dann gescrapet wird. Das Datumsformat muss dabei `JJJJ-MM` sein.

So könnten wir beispielsweise die Monate Juli, August und September 2012 in einem Aufruf erfassen:

````bash
$ python main.py --interactive DEBUG --bodyid 549c97e11ae6a013c2526808 --start 2014-01 --end 2014-03
````

Bei Verwendung der Start- und End-Option ist übrigens die Queue-Funktion implizit aktiviert. Das bedeutet, dass zunächst alle Sitzungen im angegebenen Zeitraum erfasst werden. Danach werden die Vorlagen, die in diesen Sitzungen beraten werden/wurden erfasst und mitsamt den Dateianhängen geladen.

## Wiederaufnahme nach Abbruch

Sollte ein Aufruf von ris-scraper mit aktivierter Queue unterbrochen worden sein, kann der Scrape-Vorgang fortgesetzt werden. Dazu wird ris-scraper nach dem Abbruch so aufgerufen:

````bash
$ python main.py --interactive DEBUG --bodyid 549c97e11ae6a013c2526808 --queue
````

So werden alle noch in der Queue befindlichen Aufträge abgearbeitet.

*Hierbei gilt eine Ausnahme*: Der letzte aktive Job vor dem Abbruch gilt als "in Arbeit" und wird daher nicht erneut zugewiesen. Das ist ein offenes Issue ([#19](https://github.com/marians/scrape-a-ris/issues/19)).

## Von vorn beginnen (Datenbank löschen)

**Achtung**: Hier kannst Du Dir _sehr weh tun_! Überleg Dir also gut, ob Du das willst. Wenn Du diesen Befehl in die Konsole eingibst, wird Deine Datenbank (mit allen Dateianhängen darin) ohne Nachfrage gelöscht.

````bash
$ python main.py --erase
````
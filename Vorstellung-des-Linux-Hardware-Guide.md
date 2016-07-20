_Text vom 11.07.2016, Erstellt für ikhaya.ubuntuusers.de_

## Titel: Vorstellung des Linux-Hardware-Guide

Der Linux-Hardware-Guide (www.linux-hardware-guide.de) ist 2012 aus den Hardware-Berichten des mittlerweile nicht mehr existierendem Online-Magazin "LinuxNetMag" entstanden. Ziel des Linux-Hardware-Guide ist es, Linux-Nutzern oder Linux-Interessierten eine Wissensdatenbank zur Linux-Kompatibilität von Hardware in möglichst komfortabler Weise bereitzustellen. Hierfür wird verschiedenste Hardware auf seine Linux-Kompatibilität hin untersucht und bewertet. Für jede dieser Hardware-Komponenten werden Testberichte und, falls nötig, Konfigurationsanleitungen erstellt. Zusätzlich werden dank der Mithilfe von Linux-Nutzern über eine spezielle Scan-Software automatisiert Testdaten zu Hardware-Komponenten beigetragen, um eine möglichst breite Datenbasis für die Analyse der Hardware-Kompatibilität zu erreichen. Der Linux-Hardware-Guide beschränkt sich nicht auf eine einzelne Distribution, sondern versucht stattdessen alle Linux-Distributionen zu unterstützen, um möglichst vielen Linux-Nutzern helfen zu können. Zusätzlich möchte der Linux-Hardware-Guide den Erfahrungsaustausch vereinfachen. Darum ermöglicht es die Web-Seite Linux-Nutzer zu finden, die exakt die selbe Hardware einsetzen. Denn in solchen Fällen ist eine Fehlersuche oder Konfigurationshilfe besonders erfolgversprechend. 

Es können alle möglichen Arten von Hardware in die Datenbank eingetragen werden, soweit diese in irgendeiner Weise mit Linux betrieben werden können oder auf ihnen Linux installiert werden kann (z.B. Router mit Linux als Firmware). So existieren bisher neben Einträgen zu Standard-Komponenten wie Mainboards und Laptops auch Konfigurationshilfen zu seltener eingesetzter Hardware wie Blutzucker-Messgeräten oder Wetter-Stationen. Hierbei ist es egal, ob die Hardware aktuell vertrieben wird oder bereits mehrere Jahre alt ist. Da auch Einträge zu älterer Hardware noch für einige Linux-Nutzer von Interesse sein können, werden auch diese von den Administratoren der Seite gerne veröffentlicht. Damit der Linux-Hardware-Guide bei Hardware-Käufen beratend zur Seite stehen kann, können die Hardware-Übersichten auf Linux-kompatible und käuflich erwebliche Komponenten gefiltert werden. Hierfür ist die Hardware-Datenbank des Linux-Hardware-Guide mit Angebots-Datenbanken verschiedenster Hardware-Distributoren verknüpft. Somit kann immer aktuell die Verfügbarkeit, der Marktpreise und die Preisentwicklungen einer Hardware-Komponente gesehen werden. Dies bietet den Vorteil, dass bei einer Suche nach Hardware von Beginn an diejenigen Komponenten ausgeblendet werden können, die nicht mehr vertrieben werden. Diese Anbindung an Märkte wurde für verschiedene Länder implementiert (neben Deutschland u.a. für Märkte wie USA, UK, Frankreich, Spanien, Italien). Während die deutsche Version des Linux-Hardware-Guide unter der Adresse www.linux-hardware-guide.de läuft, sind die anderen Sprachen und Märkte über www.linux-hardware-guide.com erreichbar. 

## Eintragen von Hardware
Der Linux-Hardware-Guide lebt davon, dass Linux-Nutzer Ihre Hardware in die Datenbank eintragen und deren Linux-Kompatibilität bewerten. Es hat sich gezeigt, dass dieser Schritt so einfach wie möglich gestaltet werden muss, um möglichst viele zum Mithelfen zu bewegen. Von daher wurde ein größtenteils automatisiertes Eintragen der Hardware-Informationen ermöglicht, denn ein Sammeln von Kompatibilitätsdaten in dem benötigten Umfang ist nur dann möglich, wenn es größtenteils automatisiert stattfindet. Daher ist ein Open-Source Skript erstellt worden (https://github.com/paralib5/lhg_scanner), welches den Scan der Hardware und das Hochladen der Daten zum Linux-Hardware-Guide übernimmt. Es werden hierbei vom Skript eine Reihe von Systeminformationen ausgelesen 
* 'lspci' zur Erkennung von Mainboard und PCI-Komponenten und der zugehörigen Treiber, 
* 'lsusb' zur Erkennung von USB-Komponenten, 
* 'Xorg.log' u.a. zur Erkennung der Grafikkarten-Unterstützung
* 'dmesg' zur Erkennung einer Vielzahl von Hardware-Komponenten und Treibern (z.B. Festplatten, Webcam)
* '/proc/cpuinfo' zur Identifizierung des eingesetzten CPU
* etc.

Anschließend werden diese Systeminformationen anonymisiert (d.h. es werden MAC-Adressen und IP-Adressen aus den Log-Dateien entfernt) und dann an den Linux-Hardware-Guide übertragen. Dort werden die Daten automatisch analysiert und es wird untersucht, ob die in den Daten identifizierten Hardware-Komponenten bereits in der Datenbank existieren. Über eine Web-Seite können die erkannten und nicht erkannten Hardware-Komponenten sowohl bewertet und kommentiert werden als auch Konfigurationstipps hinterlassen werden.

![Beispiel eines analysierten Hardware-Scans](http://www.linux-hardware-guide.com/wp-uploads/2016/07/LHG-Hardware-Scan-de.png)

Die noch nicht in der Hardware-Datenbank eingetragenen Komponenten werden anschließend von einem registrierten Mitglied des Linux-Hardware-Guide gesichtet, Beschreibungen z.T. noch leicht angepasst und freigegeben.

Wer die Daten nicht automatisiert hochladen möchte, kann die Informationen auch anonym <a href="http://www.linux-hardware-guide.de/hardware-eintragen">händisch eintragen</a>.

### Hardware einmalig eintragen
Wer seine Hardware einmalig in die Datenbank eintragen möchte, kann das Skript von GitHub herunterladen. Mittels des Konsolen-Programms wget geht dies z.B. durch

`wget https://raw.githubusercontent.com/paralib5/lhg_scanner/master/scan_hardware`

Das Skript kann dann die Hardware-Daten sammeln und übertragen mittels:

`perl scan_hardware`

Am Ende des Scans wird eine URL generiert, unter der die Scan-Ergebnisse eingesehen werden können, die Hardware kommentiert und deren Linux-Kompatibilität bewertet werden kann.

Das Skript hat als einzige Abhängigkeit die libwww-perl Bibliothek, die, falls nicht unter Ubuntu bereits installiert, mittels 

`sudo apt-get install libwww-perl`

nachinstalliert werden kann.

### Kontinuierliches eintragen 
Unter Ubuntu und anderen Debian-basierten Distributionen kann die oben erwähnte Scan-Software auch mittels eines Software-Pakets als Hintergrund-Dienst installiert werden, der automatisch den Linux-Hardware-Guide informiert, wenn neue Hardware-Komponenten an das Linux-System angeschlossen werden. Dieses Software-Paket wird mittels Launchpad bereitgestellt: https://launchpad.net/linux-hardware-guide

Um die Software über den Paketmanager installieren zu können, muss das zugehörige Repository dem Ubuntu-System hinzugefügt werden (wie immer gilt: Zusätzliche Fremdquellen können das System gefährden)

`sudo add-apt-repository ppa:linux-hardware-guide/ppa`

`sudo apt-get update`

2) Die Installation des Pakets erfolgt daraufhin mittels:

`sudo apt-get install linux-hardware-guide`

Der erste Hardware-Scan wird daraufhin automatisch ausgeführt. Die Scan-Ergebnisse können mittels des Programms “LHG Connector” angeschaut werden, welches in der Dash auffindbar ist. Dort kann dann auch die Linux-Kompatibilität der Komponenten bewerten und kommentiert werden.

### Hardware-Profile erstellen
Beim Linux-Hardware-Guide sollen Linux-Nutzer Hilfe von anderen Nutzern identischer Hardware finden können. Somit kann unter Umständen eine viel effektivere Konfigurationshilfe erreicht werden. Zu diesem Zweck kann jeder Nutzer ein Hardware-Profil erstellen, in dem er alle Komponenten verwaltet, die er selbst besitzt, zu denen er Hilfe geben möchte oder zu denen er die Diskussionen anderer Nutzer mitverfolgen möchte.

Die eingetragenen Hardware-Komponenten lassen sich daraufhin über den Menü-Eintrag "Mein Hardware-Profil" verwalten. Neue Komponenten lassen sich dem Profil jederzeit über die Übersichtsseite seiner Hardware-Scans oder über die jeweilige Artikel-Seite der Hardware-Komponenten hinzufügen. 

![Bearbeitung des Hardware-Profils](http://www.linux-hardware-guide.de/wp-uploads/2016/07/LHG-Hardware-Profile.png)

## Mitgestaltung und Software-Entwicklung
Ohne zu sehr auf die Details der im Hintergrund arbeitenden Server (genutzt wird Ubuntu, Apache, NGINX, MySQL) einzugehen, sei zumindest folgendes über die zum Einsatz kommende Software erzählt:
 
Als Content Management System (CMS) wird beim Linux-Hardware-Guide auf Wordpress gesetzt, welches das Frontend zum Nutzer bereitstellt. Ein Großteil der Logik für die Visualisierung der gesammelten Daten wird mittels selbst erstellter oder adaptierter Wordpress Plugins erreicht. Die Software des Linux-Hardware-Guide ist auf GitHub als Open Source veröffentlicht (https://github.com/cptpike/linuxhardwareguide) und wird dort kontinuierlich weiterentwickelt. Dort ist jeder eingeladen, an der Entwicklung des Linux-Hardware-Guide mitzuhelfen. Hierbei gibt es eine Vielzahl an Möglichkeiten, wie man bei der Seite mitgestalten kann:
* _Hardware eintragen_: Die einfachste und wahrscheinlich trotzdem wichtigste Möglichkeit beim Linux-Hardware-Guide beizutragen, ist das Hochladen seiner Hardware-Informationen in die Datenbank (s.o.). Außerdem hilft es anderen Nutzern, zur Hardware Kommentare zu hinterlassen, deren Linux-Kompatibilität zu bewerten, anderen Nutzern in den Foren hilfreich zur Seite zu stehen, oder einfach nur Fehler in den Texten zu melden bzw. diese mittels CMS sofort zu korrigieren.    

* _Lokalisierung_: Der Linux-Hardware-Guide ist in verschiedensten Sprachen übersetzt worden. Nur zum Teil konnte hierbei auf Muttersprachler zurückgegriffen werden, so dass einige Abschnitte eine unvollständige oder sogar fehlerhafte Übersetzung haben. Ein Großteil der Artikelbeschreibungen werden auf Englisch eingereicht und müssen dann von Helfern mittels des CMS in die andere Sprachen übersetzt werden. Für alle diese Arbeiten wird jede Hilfe von Personen mit den notwendigen Sprachkenntnissen gerne gesehen.

* _Design_: Der Linux-Hardware-Guide ist für jede Unterstützung oder jeden Ratschlag zur Verbesserung des Webseiten-Designs dankbar. Wer Interesse daran hat, die Gestaltung der Seiten zu verbessern, ist herzlich eingeladen. Außerdem besteht der Wunsch, für die Version 1.2 des Linux-Hardware-Guide ein "Responsive Design" einzuführen, um auf die separate Web-Seite für Mobilgeräte (siehe http://m.linux-hardware-guide.de) verzichten zu können. Hier wartet viel Arbeit und Unterstützung wird dankend angenommen.  

* _Software-Entwicklung_: Aufgrund des Einsatzes von PHP und Wordpress ist die Einstiegshürde für die Software-Entwicklung wahrscheinlich niedriger, als bei manchen anderen Linux-Projekten. Aufgrund des Einsatzes von Wordpress als CMS existiert bereits eine Fülle an Dokumentation, wie die Funktionsweise Seite angepasst oder erweitert werden kann. 

Jeder, der beim Linux-Hardware-Guide mithelfen möchte, wird am Anfang wahrscheinlich etwas Hilfe benötigen. Aus diesem Grund wurde eine Mailingliste unter https://lists.sourceforge.net/lists/listinfo/linuxhardwareguide-mailinglist eingerichtet, um neue Ideen zu diskutieren und Hilfe zu finden. Wer einen Gihub-Account besitzt, kann Ideen für Verbesserungen, Fehlermeldungen etc. auch in unserem "Issue Tracker" (https://github.com/cptpike/linuxhardwareguide/issues) eintragen.


## Finanzierung des Projekts
Beim Linux-Hardware-Guide bestand von Anfang an die Absicht, eine sich selbst finanzierende Hardware-Datenbank zu erschaffen. Zu viele Linux Hardware-Datenbanken waren bereits entstanden und wieder verschwunden, da Pflege und Entwicklung eines derartigen Angebots viele Ressourcen benötigt, sowohl personell als auch finanziell. Selbst diejenigen Datenbanken, die von RedHat, Suse oder Ubuntu initiiert wurden, sind mittlerweile entweder eingestellt worden oder größtenteils eingeschlafen. Durch die Eigenfinanzierung soll gewährleistet werden, dass der Dienst sich langfristig selbst trägt (d.h. Server-Kosten gedeckt werden können) aber auch dringende Dienstleistungen notfalls eingekauft werden können (z.B. Beauftragung von Übersetzungbüros), falls sich keine freiwilligen Helfer finden. Außerdem mussten wir lernen, das viele Hardware-Hersteller nur geringes Interesse am Linux-Markt haben und daher die Kosten für das Bereitstellen von Test-Hardware vollständig vom Linux-Hardware-Guide getragen werden müssen.  

Die Finanzierung des Linux-Hardware-Guide basiert hauptsächlich auf der Zusammenarbeit mit verschiedensten Hardware-Distributoren, wobei Amazon aufgrund seiner internationalen Ausrichtung und der großen Produktpalette der am häufigsten vertretene Anbieter innerhalb der Hardware-Datenbank ist. Es gibt allerdings auch eine Reihe anderer Hardware-Anbieter neben Amazon beim Linux-Hardware-Guide. Weitere Einnahmequellen wie Spenden oder Werbebanner spielen bisher eine untergeordnete Rolle bei der Finanzierung. 

Bei den Hardwarekäufen, die über die Webseite vermittelt werden, gibt es eine finanzielle Beteiligung für den Linux-Hardware-Guide. Durch diese können die anfallenden Kosten gedeckt werden. Andererseits erhält der Linux-Hardware-Guide dadurch den Zugriff auf die Produkt-Datenbanken der Hardware-Distributoren, welche benötigt werden, um für die jeweiligen Länder und Märkte die käuflich erhältliche Hardware herauszufiltern.

Beginnend mit dem ersten Juli 2016 ermöglicht der Linux-Hardware-Guide seine Gewinne an Linux- & FOSS-Projekte zu spenden, d.h. sämtliche Überschüsse die wir über unsere Partnerprogramme mit Hardware-Distributoren eingenommen haben werden (nach Bezahlung unserer Server-Miete) ausgeschüttet. Alle Nutzer des Linux-Hardware-Guide bestimmen, welche Projekte hierbei finanziell unterstützt werden sollen. Jeder Nutzer kann seine Stimme einem Projekt geben und wird somit zu einem "Sponsor" dieses Projektes. Abhängig davon, wie aktiv der Sponsor sich am Linux-Hardware-Guide beteiligt, sammelt er automatisch sogenannte Karma-Punkte. Die Summe der im Quartal gesammelten Karma-Punkte legen fest, über welchen Anteil der Spenden-Summe der jeweilige Sponsor bestimmen kann. Dies bedeutet, dass je aktiver ein Nutzer an der Seite mitarbeitet, desto größer letztendlich die Spendensumme an sein bevorzugtes Linux-/FOSS-Projekt am Ende des Quartals wird. Gleichzeitig wird die Gesamt-Spendensumme durch sämtliche der über den Linux-Hardware-Guide getätigten Käufe bestimmt.

Bisher stehen z.B. FSF, Apache Software Foundation, Linux Mint, etc. als unterstützbare Projekte zur Auswahl. Es können aber jederzeit weitere Spenden-Empfänger vorgeschlagen werden, wenn diese sich für die Förderung oder Weiterentwicklung von Linux einsetzen. Am einfachsten kann man derartige Projekte Vorschlagen, indem man über die <a href="https://lists.sourceforge.net/lists/listinfo/linuxhardwareguide-mailinglist">Mailingliste</a> das Linux-Hardware-Guide Team kontaktiert.

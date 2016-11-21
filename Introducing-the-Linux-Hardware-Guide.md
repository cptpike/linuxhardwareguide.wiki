_The  <a href="http://www.linux-hardware-guide.de" rel="nofollow" class="external">Linux-Hardware-Guide</a> evolved in 2012 from the hardware articles of the no longer existing online magazine &quot;LinuxNetMag&quot;. The aim of the Linux-Hardware-Guide is to provide a knowledge base and hardware compatibility list to Linux users and Linux starters in a convenient way._

For the knowledge base all types of hardware are tested for their Linux compatibility and get rated. For all investigated hardware components a test report is created and, if necessary, additional Linux configuration help is provided. Furthermore, Linux users can enter their hardware and transmit hardware details and test results to the knowledge base with a dedicated scan software. This allows creating a broad data basis and semi-automatic filling of the knowledge. The Linux-Hardware-Guide is not limited to a single Linux distribution but instead tries to support all distributions (currently, it supports 27 different Linux distributions) in order to support as many Linux users as possible. Additionally, the Linux-Hardware-Guide facilitates the knowledge transfer between Linux users who have exactly the same hardware under operation, because problem finding and solving often is much easier if someone with exactly the same hardware is available. 

All types of hardware can be added to the data base, as long at its usage is somehow related to Linux or Linux can be installed on it (e.g. routers with Linux firmware installed). Hence, in addition to standard components like mainboards and laptops the Linux-Hardware-Guide also includes Linux configuration advice for more exotic hardware like blood glucose meters or weather stations. Hardware can be added even if it has officially been discontinued, because even than it still can be of interest to other Linux users. The components can be added by a dedicated scan script which identifies the local hardware and creates the corresponding database entry for the Linux-Hardware-Guide, if necessary. 

If a Linux users is searching for new and Linux compatible hardware, the Linux-Hardware-Guide can be configured to show only hardware components that are supported by Linux and are available in his country. This is made possible by linking the hardware database with data bases of different hardware suppliers and allows us to show availability of components for certain countries, actual market prices, and price trends for all hardware components. It allows the Linux user to filter out in the search results all the components that are not available or not compatible. This linking to selling markets is available for 11 countries including USA, UK, France, Spain, Italy, and Germany. These markets are available under <a href="http://www.linux-hardware-guide.com" rel="nofollow" class="external">linux-hardware-guide.<strong>com</strong></a> except for the German market which has a dedicated web server under <a href="http://www.linux-hardware-guide.de" rel="nofollow" class="external">linux-hardware-guide.<strong>de</strong></a>.

The data base currently contains 2.578 hardware components with 5374 user ratings of their Linux compatibility and 900 user comments describing its compatibility in more details. Until now 840 hardware scans were uploaded to the database from 28 different distributions (and 96 different variants of these distribution, e.g., Ubuntu 15.10, 16.04, 64bit, 32bit ...). Most of these scans (i.e. 486)  were uploaded from Ubuntu distributions.

## Add hardware to the Linux-Hardware-Guide
The Linux-Hardware-Guide relies on Linux users who upload their hardware data to the database and rate its Linux compatibility. Over the years we learned that this only works if we make this process as convenient as possible to encourage as many users as possible. Therefore, entering new hardware information was automated as much as possible, because creating an up-to-date database was more or less impossible otherwise. 

This automation is achieved by a dedicated <a href="https://github.com/paralib5/lhg_scanner">Open Source script</a>, which scans the hardware and uploads the scan results to the Linux-Hardware-Guide. This scan reads out several system related data:
 
<ul>
<li>&#39;lspci&#39; to identify mainboard and additional PCI components and the drivers which are used by the Linux kernel for this component</li>

<li>&#39;lsusb&#39; to identify components connected via USB</li>

<li>&#39;Xorg.log&#39; is used to recognize the compatibility of graphic cards and human interface devices</li>

<li>&#39;dmesg&#39; allows us to recognize several hardware components and their compatibility (e.g., hard drives, webcams)</li>

<li>&#39;/proc/cpuinfo&#39; to identify the used CPU and the compiler flags that it supports</li>

<li>etc.</li>
</ul>

Before uploading these data they are made anonymous, i.e. MAC addresses and IP addresses and other sensitive data is removed from the log file, and afterwards uploaded to the Linux-Hardware-Guide. There, this data is automatically analyzed and identified hardware components are compared with existing entries of the database. A web page which is created for each upload allows to rate the hardware and to comment on its compatibility. There, you can also leave tips for other users what configurations steps might be needed to make the hardware work under Linux.

<img src="http://www.linux-hardware-guide.com/wp-uploads/2016/07/LHG-Hardware-Scan.png" alt="Example of an uploaded hardware scan"/>
Example of an uploaded hardware scan

Hardware components which are new to the database are reviewed by one of the members of the Linux-Hardware-Guide. The corresponding hardware description is modified, if needed, and published afterwards.

## Enter your hardware data with one scan
Who wants to enter his hardware components to the database can download the script from <a href="https://github.com/paralib5/lhg_scanner">GitHub</a>, e.g., under console with the console program wget:

`wget https://raw.githubusercontent.com/paralib5/lhg_scanner/master/scan_hardware`

This scripts collects all data and transfers it to the Linux-Hardware-Guide by

`perl scan_hardware`

At the end of the scan a URL is shown where the scan results can be viewed, hardware compatibility can be rated and comments can be left.

The script uses the library libwww-perl which. This library can be installed under Debian and Debian based distributions like Ubuntu by

`sudo apt-get install libwww-perl`

## Enter your hardware data with regular scans
Under Ubuntu and other Debian based distribution the scan software can also be installed as a background service, which automatically informs the Linux-Hardware-Guide if a new hardware component is connected. Under Ubuntu, this version of the scan software can be installed via the package manager by adding the corresponding repository to the Ubuntu system:

`sudo add-apt-repository ppa:linux-hardware-guide/ppa`
`sudo apt-get update`


Afterwards, installation of the scan software by the package manager is possible

`sudo apt-get install linux-hardware-guide`

The first hardware scan is executed immediately. The scan results can be viewed with the program “LHG Connector” which can be found under Ubuntu's Dash or by the command

`lhg-connector`

## Your hardware profile

<img src="http://www.linux-hardware-guide.com/wp-uploads/2016/11/LHG-Hardware-Profile.png" alt="LHG hardware profile" /> 

<p>
The Linux-Hardware-Guide tries to connect Linux users of same hardware because it is much more promising to successfully help each other if people provide support while they use the same hardware and possibly the same Linux distribution. Therefore, users can create a hardware profile which lists all the components that they use or to which they would like to provide configuration support to other Linux users. Registered users can manage all these components under the menu entry &quot;My Hardware Profile&quot;. New components can simply be added to this profile from the overview page that is provided after a hardware scan or via each hardware article of the Linux-Hardware-Guide.  

##Open Source: Participation and software development
Without going into too many details of the used infrastructure (basically, we use Ubuntu, Apache, NGINX, MySQL for our services) at least some info of the used software:
 
The content management system which provides the front-end to the users of the Linux-Hardware-Guide bases on Wordpress. The visualization of the collected data for each hardware component and the communication between the users base on own or adapted Wordpress plugins. The software of the Linux-Hardware-Guide is published at <a href="https://github.com/cptpike/linuxhardwareguide">GitHub</a> under an Open Source licence and is under constant development. Everyone is invited to participate and to modify the code, which mainly bases on PHP. Thanks to the well documented plugin interface of Wordpress the Linux-Hardware-Guide is quite flexible and new features can quickly be added by enhancing the existing plugins or by adding a completely new plugin to the CMS. 

However, even if you are not a programmer there are also other ways to support the Linux-Hardware-Guide:

<ul>
<li><b>Add Hardware:</b> The easiest way to support the Linux-Hardware-Guide is by adding new hardware components. Furthermore, rating hardware or leaving comments and configuration tips for hardware articles that you use under Linux helps other users a lot. You can also inform us via the comments for updates regarding hardware compatibility if an article is not up-to-date. 

<li><b>Language localization:</b> The Linux-Hardware-Guide tries to be useful for as many users as possible. Therefore, we provide our pages and texts in several languages. However, we do not have native speakers in our teams for all of them and consequently, several translations are incomplete. Most article descriptions and configurations tips are provided in English and have to be translated from our users into other languages. We therefore are always grateful if someone can support us for a certain language. 

<li><p><b>Design</b>: We are mainly programmers but not really designers. We therefore appreciate every support or advice regarding our web site's design. If you would like to work on this aspect of the page you are welcome to do so. One of our aims for the version 1.2 of the Linux-Hardware-Guide is to get rid of dedicated mobile version of the web page (available at <a href="http://m.linux-hardware-guide.com">http://m.linux-hardware-guide.com</a>) and use a  &quot;Responsive Design&quot; instead.
</ul>

If you would like to contribute to the Linux-Hardware-Guide you probably will need some guidance at the beginning. For this, we created a <a href="https://lists.sourceforge.net/lists/listinfo/linuxhardwareguide-mailinglist">mailing list</a> where ideas can be exchanged and the other members of the team can help you how to start. If you have a GitHub account you can also report bugs in our <a href="https://github.com/cptpike/linuxhardwareguide/issues">Issue Tracker</a>.

## Financing of the project

Beim Linux-Hardware-Guide bestand von Anfang an die Absicht, eine sich selbst finanzierende Hardware-Datenbank zu erschaffen. Zu viele Linux Hardware-Datenbanken sind bereits entstanden und wieder verschwunden, da Pflege und Entwicklung eines derartigen Angebots viele Ressourcen benötigt, sowohl personell, als auch finanziell. Selbst diejenigen Datenbanken, die von RedHat, Suse oder Ubuntu initiiert wurden, sind mittlerweile entweder eingestellt worden oder größtenteils eingeschlafen. Durch die Eigenfinanzierung soll gewährleistet werden, dass der Dienst sich langfristig selbst trägt (d.h. Server-Kosten gedeckt werden können) aber auch dringende Dienstleistungen notfalls eingekauft werden können (z.B. Beauftragung von Übersetzungsbüros), falls sich keine freiwilligen Helfer finden. Außerdem mussten wir lernen, das viele Hardware-Hersteller nur geringes Interesse am Linux-Markt haben und daher die Kosten für das Bereitstellen von Test-Hardware vollständig vom Linux-Hardware-Guide getragen werden müssen.</p><p>Die Finanzierung des Linux-Hardware-Guide basiert hauptsächlich auf der Zusammenarbeit mit verschiedensten Hardware-Distributoren, wobei Amazon aufgrund seiner internationalen Ausrichtung und der großen Produktpalette der am häufigsten vertretene Anbieter innerhalb der Hardware-Datenbank ist. Es gibt allerdings auch eine Reihe weiterer Hardware-Anbieter. Weitere Einnahmequellen wie Spenden oder Werbebanner spielen bisher eine untergeordnete Rolle.</p><p>Bei den Hardwarekäufen, die über die Webseite vermittelt werden, gibt es eine finanzielle Beteiligung für den Linux-Hardware-Guide. Durch diese können die anfallenden Kosten gedeckt werden. Andererseits erhält der Linux-Hardware-Guide dadurch den Zugriff auf die Produkt-Datenbanken der Hardware-Distributoren, welche benötigt werden, um für die jeweiligen Länder und Märkte die käuflich erhältliche Hardware herauszufiltern.</p><p>Beginnend mit dem 1. Juli 2016 ermöglicht der Linux-Hardware-Guide, seine Gewinne an Linux- &amp; FOSS-Projekte zu spenden. Dafür werden sämtliche über die Partnerprogramme erzielten Überschüsse abzüglich der Server-Miete ausgeschüttet. Alle Nutzer des Linux-Hardware-Guide bestimmen, welche Projekte hierbei finanziell unterstützt werden sollen. Jeder Nutzer kann seine Stimme einem Projekt geben und wird somit zu einem &quot;Sponsor&quot; dieses Projektes. Abhängig davon, wie aktiv der Sponsor sich am Linux-Hardware-Guide beteiligt, sammelt er automatisch sogenannte Karma-Punkte. Die Summe der im Quartal gesammelten Karma-Punkte legt fest, über welchen Anteil der Spenden-Summe der jeweilige Sponsor bestimmen kann. Dies bedeutet, je aktiver ein Nutzer an der Seite mitarbeitet, desto größer ist letztendlich die Spendensumme an sein bevorzugtes Linux-/FOSS-Projekt am Ende des Quartals. Gleichzeitig wird die Gesamt-Spendensumme durch sämtliche der über den Linux-Hardware-Guide getätigten Käufe bestimmt.</p><p>Bisher stehen z.B. die Free Software Foundation, Apache Software Foundation, Linux Mint, etc. als unterstützbare Projekte zur Auswahl. Es können aber jederzeit weitere Spenden-Empfänger vorgeschlagen werden, wenn diese sich für die Förderung oder Weiterentwicklung von Linux einsetzen. Am einfachsten kann man derartige Projekte über die <a href="https://lists.sourceforge.net/lists/listinfo/linuxhardwareguide-mailinglist" rel="nofollow" class="external">Mailingliste</a> vorschlagen.</p>
_The aim of the  <a href="http://www.linux-hardware-guide.com">Linux-Hardware-Guide</a> is to provide a knowledge base and hardware compatibility list to Linux users and Linux starters in a convenient way. It is developed as self-financing Open Source project and evolved in 2012 from the hardware articles of the no longer existing online magazine &quot;LinuxNetMag&quot;._

For the knowledge base all types of hardware are tested for their Linux compatibility and get rated. For all investigated hardware components a test report is created and, if necessary, additional Linux configuration help is provided. Furthermore, Linux users can enter their hardware and transmit hardware details and test results to the knowledge base with a dedicated scan software. This allows creating a broad data basis and semi-automatic filling of the knowledge. The Linux-Hardware-Guide is not limited to a single Linux distribution but instead tries to support all distributions (currently, it supports 27 different Linux distributions) in order to support as many Linux users as possible. Additionally, the Linux-Hardware-Guide facilitates the knowledge transfer between Linux users who have exactly the same hardware under operation, because problem finding and solving often is much easier if someone with exactly the same hardware is available. 

All types of hardware can be added to the data base, as long at its usage is somehow related to Linux or Linux can be installed on it (e.g. routers with Linux firmware installed). Hence, in addition to standard components like mainboards and laptops the Linux-Hardware-Guide also includes Linux configuration advice for more exotic hardware like blood glucose meters or weather stations. Hardware can be added even if it has officially been discontinued, because even than it still can be of interest to other Linux users. The components can be added by a dedicated scan script which identifies the local hardware and creates the corresponding database entry for the Linux-Hardware-Guide, if necessary. 

If a Linux users is searching for new and Linux compatible hardware, the Linux-Hardware-Guide can be configured to show only hardware components that are supported by Linux and are available in his country. This is made possible by linking the hardware database with data bases of different hardware suppliers and allows us to show availability of components for certain countries, actual market prices, and price trends for all hardware components. It allows the Linux user to filter out in the search results all the components that are not available or not compatible. This linking to selling markets is available for 11 countries including USA, UK, France, Spain, Italy, and Germany. These markets are available under <a href="http://www.linux-hardware-guide.com">www.linux-hardware-guide.com</a> except for the German market which has a dedicated web server under <a href="http://www.linux-hardware-guide.de">www.linux-hardware-guide.de</a>.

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
<i>Figure: Example of an uploaded hardware scan</i>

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

<img src="http://www.linux-hardware-guide.com/wp-uploads/2016/11/LHG-Hardware-Profile.png" alt="LHG hardware profile" /><i>Figure: Typical LHG hardware profile</i> 

The Linux-Hardware-Guide tries to connect Linux users of same hardware because it is much more promising to successfully help each other if people provide support while they use the same hardware and possibly the same Linux distribution. Therefore, users can create a hardware profile which lists all the components that they use or to which they would like to provide configuration support to other Linux users. Registered users can manage all these components under the menu entry &quot;My Hardware Profile&quot;. New components can simply be added to this profile from the overview page that is provided after a hardware scan or via each hardware article of the Linux-Hardware-Guide.  

## Open Source - Participation and software development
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
From the beginning of the project there was the idea that this hardware database should finance itself. Too many hardware databases have been created in the past and vanished again, because administration and development of such a service needs many resources, financially and in terms of staffing. Even the Linux Hardware Compatibility Lists that were initiated by companies like RedHat, SuSE, or Ubuntu were discontinued in the meantime because it is such a huge task. 

Due to the self-financing of the project we want to ensure that the Linux-Hardware-Guide can run on a long-term (i.e. that all server costs are covered) but also urgent services can be bought (e.g., services of translation bureaus can be purchased), if no community supporters are found. Furthermore, we had to learn that many hardware manufacturers are not really interested in the Linux marked and are not willing to provide test hardware without fees.

The financing of the Linux-Hardware-Guide mainly bases on collaborations with hardware distributors. Due to its many international branches, Amazon has the biggest portfolio in our hardware database. However, there are also other hardware distributors available. These collaborations allow us to receive a commission with each hardware component which is bought through our web page but also allows us to access the product databases of the hardware distributors. These databases are needed to provide up-to-date information like product availability, prices and price trends for the corresponding markets.

Additionally, the Linux-Hardware-Guide has a donation program which distributes its profit (i.e. after the server rent has been paid) to other Linux- &amp; FOSS projects. All users of the Linux-Hardware-Guide can decide to whom the donation should go and therefore each user automatically becomes a sponsor of a project that he likes to support. Depending on how active a user contributes to the Linux-Hardware-Guide he collects Karma points. The more Karma points he has the more influence the user has on how the donations are split between the Linux- & FOSS projects. Additionally, every hardware scan automatically results in a donation to the Linux distribution from which this hardware data was uploaded (if the Linux distribution accepts donations). 

<img src="http://www.linux-hardware-guide.com/wp-uploads/2016/11/LHG-Distribution-Donations.jpeg" alt="Distribution of donations"/>
<i>Figure: Distribution of donations to other Linux- & FOSS projects (see <a href="http://www.linux-hardware-guide.com/donations">up-to-date distribution</a>)</i>

## Links
<ul>
<li>Linux-Hardware-Guide international page: <a href="http://www.linux-hardware-guide.com">www.linux-hardware-guide.com</a>
<li>Linux-Hardware-Guide German page: <a href="http://www.linux-hardware-guide.de">www.linux-hardware-guide.de</a>
<li>GitHub page of LHG web service: <a href="https://github.com/cptpike/linuxhardwareguide">https://github.com/cptpike/linuxhardwareguide</a>
<li>Issue tracker: <a href="https://github.com/cptpike/linuxhardwareguide/issues">https://github.com/cptpike/linuxhardwareguide/issues</a>
<li>Hardware Scan Script GitHub page: <a href="https://github.com/paralib5/lhg_scanner">https://github.com/paralib5/lhg_scanner</a>
<li>Mailing list: <a href="https://lists.sourceforge.net/lists/listinfo/linuxhardwareguide-mailinglist">https://lists.sourceforge.net/lists/listinfo/linuxhardwareguide-mailinglist</a>

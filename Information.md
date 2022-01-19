1 Bedrijfsinformatie
Opleidingsinstituut Prestina is een klein, particulier opleidingsinstituut in de plaats Bennebroek. Er wordt in kleine klassen en op een hoog niveau lesgegeven in moderne vreemde talen. K. Klooster is directeur-eigenaar van het opleidingsinstituut. Steeds meer mensen schrijven zich in als student bij opleidingsinstituut Prestina.

2 Huidige situatie
In de locatie Bennebroek ligt een bekabeld netwerk. Elk leslokaal is voorzien van werkplekken voor de studenten en de docenten. Deze werkplekken zijn voorzien van vaste pc’s. Ook is in elk lokaal een netwerkprinter aanwezig.
Op de nieuwe locatie in Alkmaar is de realisatie vergevorderd. De serverruimte, de leslokalen en een apart toetslokaal zijn ingericht. Het aanleggen van de bekabeling is afgerond en in de serverruimte is een serverrack geplaatst. In deze ruimte bevindt zich ook de aansluiting naar het internet. 

3 Gewenste situatie
3.1 Algemeen
De netwerken van de locaties Bennebroek en Alkmaar zijn via een beveiligde verbinding met elkaar gekoppeld.

3.2 Aanpassing locatie Bennebroek
De router heeft een beveiligde verbinding met Alkmaar. Verkeer van de toetsserver, de domain controller en het beheernetwerk wordt toegestaan op die beveiligde verbinding.

3.3 Aanpassing locatie Alkmaar
Het netwerk wordt gebouwd volgens het drie lagen hiërarchische model, met access, distribution en core layer.
De core router verzorgt de toegang tot internet en zorgt voor de beveiligde verbinding met Bennebroek.
Alle gebruikers hebben toegang tot het internet, behalve de toetsgebruikers.
De toetsserver kan over de beveiligde verbinding toetsen ophalen bij de toetsserver in Bennebroek. Verkeer van en naar het beheernetwerk wordt toegestaan op die beveiligde verbinding.
DC’s communiceren met elkaar via de beveiligde verbinding.
Gebruikers melden zich aan op een lokale server. Deze server maakt deel uit van het domein Prestina. 
Er zijn gescheiden netwerken voor beheer, leerling, docent en gezamenlijke netwerken voor de domain controller en de printers. Daarnaast is er een strikt gescheiden netwerk in het toetslokaal.
Het IP-plan is, afgezien van het eerste deel van het adres, zoveel mogelijk gelijk zijn aan dat van Bennebroek.
Printers, servers en netwerkverbindingsapparatuur hebben statische adressen. De rest van het netwerk heeft een dynamisch adres. Het leerlingnetwerk en het docentennetwerk krijgen beiden een eigen centrale opslag voor data.
Het docenten- en leerlingennetwerk hebben draadloze toegang. Printers, servers en beheerpc hebben een vaste aansluiting .
Het toetslokaal is volledig bedraad. In dit netwerk zijn 24 pc’s, een server en een printer opgenomen. De server heeft de rollen domain controller voor het toetsdomein, DHCP-server en fileserver. De toetspc’s, toetsprinter en toetsgebruikers maken deel uit van dit domein. 

4 Beheer
Vanaf een beheerpc kunnen alle servers, printers en netwerkverbindingsapparaten in het gehele domein worden beheerd.

5 Beveiliging
•	Per gebruiker c.q. afdeling wordt bepaald tot welk netwerk toegang verleend wordt. Voor de gebruikers en toetsbeheerders/examenleiders gelden specifieke eisen. Deze zijn apart beschreven.
•	Het verkeer tussen de vestigingen Alkmaar en Bennebroek is versleuteld.
•	Het netwerk in het toetslokaal geeft geen toegang tot het internet en is van buitenaf alleen door de beheerders te benaderen.
•	Alle netwerkcomponenten moeten zijn voorzien van wachtwoorden. Remote beheer is ook beveiligd met een wachtwoord.
•	De access points zijn beveiligd.


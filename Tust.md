Korte uitleg is dat stored procedures logica verplaatsen van de .NET code naar de database, waardoor bij wijzigingen de database aangepast dient te worden waarvoor aparte logica voor het uitrollen geschreven moet worden of de aanpassingen handmatige gedaan moeten worden, hetzelfde geldt voor SQL service broker die bedoelt is voor in-database communicatie via queues) en dus buiten de database lastig te beheren is in versiebeheer, dit komt kort gezegd ook neer op de verplaatsen van logica in .NET naar de database.

Hieronder voor de geinteresseerden nog mijn uitleg en overwegingen.

**Stored procedures**

 De redenen dat er stored procedure gebruikt worden zijn:

1. Voldoen aan de referentie architectuur.
2. Het kunnen blijven koppelen met bijvoorbeeld *access* applicaties.

Het nadeel van stored procedures is dat ze volledig in SQL server zijn opgenomen, en dus in principe buiten ons versiebeheer leven (Azure Devops), nu kunnen we er een koppelvak tussenbouwen in .NET maar dan zouden we in principe direct data in de database tabellen kunnen schrijven en de logica in .NET opnemen, waardoor het makkelijker te beheren valt via Azure Devops. 

Natuurlijk is het ook mogelijk om het beheer via Azure Devops te doen maar dan zou daarvoor een grotendeels zelf geschreven stappenplan in Azure Devops moeten worden opgenomen. 

Verder weet ik dat Microsoft Access (en alle andere office applicaties) in principe niet hoeft te communiceren via *stored procedures* maar ook via een .NET bouwblok kan communiceren. (zie: [Calling XML Web Services from Office VBA Using the Web Service References Tool | Microsoft Docs](https://docs.microsoft.com/en-us/previous-versions/office/developer/office-xp/aa140260(v=office.10)?redirectedfrom=MSDN)). 

**SQL Service broker**

Eigenlijk geld hetzelfde, wat betreft SQL,  voor de *Service broker* (de 'engine'). Ook deze wordt in SQL geschreven via een SQL Message broker implementatie https://docs.microsoft.com/en-us/sql/database-engine/configure-windows/sql-server-service-broker?view=sql-server-ver15). Deze broker koppelt een applicatie via een stored procedure aan MQ (MQ is een message queue applicatie).

De functionaliteit die we van de *SQL Service broker* gaan gebruiken is nagenoeg gelijk aan wat IBM MQ ook al doet (en kan), dus het is meer een eigen MQ implementatie alleen voor LIV. 

De risico's die hier aanwezig zijn:

- Zeer specifieke SQL implementatie, via apart component.
- Niet zonder aangepaste logica te deployen via azure devops.
- Extra man-in-the-middle. 

De applicatie bestaat uit behoorlijk wat onderdelen, en het uitrollen van het geheel na een wijziging is best lastig zonder gebruik van azure devops.

Bronnen:

[design - Pros and Cons of holding all the business logic in stored procedures in web application - Software Engineering Stack Exchange](https://softwareengineering.stackexchange.com/questions/158534/pros-and-cons-of-holding-all-the-business-logic-in-stored-procedures-in-web-appl)

[business logic - Do stored procedures violate three-tier separation? - Software Engineering Stack Exchange](https://softwareengineering.stackexchange.com/questions/170808/do-stored-procedures-violate-three-tier-separation)

[coding standards - Database Application Design Best Practices - Software Engineering Stack Exchange](https://softwareengineering.stackexchange.com/questions/103779/database-application-design-best-practices)
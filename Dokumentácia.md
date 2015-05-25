Text dostupný aj na internetovej stránke projektu:
http://vaclavstebra.github.io/pb138-salary-statistics/

### Návrh aplikácie
Webový portál ponúka porovnanie štatistických údajov platov v období definovanom používateľom, ktoré sú rozdelené do piatich hlavných kategórií – platy podľa vekovej skupiny, dosiahnutého vzdelania, regiónu, prevažujúcej činnosti (SK NACE a CZ-NACE) a hlavných tried klasifikácie zamestnania (SK ISCO a CZ-ISCO). Tieto je možné ďalej filtrovať na základe krajiny a obdobia.  
Používateľ má možnosť takto vzniknuté skupiny porovnávať medzi sebou na základe ich zobrazenia v tabuľke alebo grafom. Je dostupných niekoľko typov grafov pre čo najväčšiu užívateľskú prívetivosť.

### Riešenie
Aplikácia je postavená na návrhovom vzore MVC (model-view-controller).  
Implementovaná je v programovacom jazyku Java, vo verzii SE 8 a EE 7.  
Na frontende je použitý framework Bootstrap, vizualizáciu dát za pomoci grafov zabezpečuje javascriptová knižnica Highcharts JS.  
Dáta sú uložené v relačnej databáze JavaDB (Apache Derby).  

### UML diagramy
Bližší pohľad na **Model** vrstvu:
![Model layer](http://vaclavstebra.github.io/pb138-salary-statistics/images/Model.png)

Bližší pohľad na **Controller** vrstvu:
![Controller layer](http://vaclavstebra.github.io/pb138-salary-statistics/images/Controller.png)

Bližší pohľad na **Parsery**:
![Parsers](http://vaclavstebra.github.io/pb138-salary-statistics/images/Parser.png)

Celkový prehľad riešenia:
![Parsers](http://vaclavstebra.github.io/pb138-salary-statistics/images/Overview.png)

# UUPZ-Projekt
Projekt iz predmeta uvod u podatkovnu znanost - Wine Quality
Wine Quality – Analiza kvalitete vina
Skup podataka

U projektu koristimo skup podataka Wine Quality iz repozitorija UCI Machine Learning Repository.

Podaci se odnose na crno i bijelo vino Vinho Verde sa sjevera Portugala. Svaki redak predstavlja jedan uzorak vina.

Datoteka	Vrsta vina	Broj uzoraka
winequality-red.csv	Crno vino	1.599
winequality-white.csv	Bijelo vino	4.898
Ukupno		6.497
Fizikalno-kemijska mjerenja

Svaka datoteka sadrži 11 ulaznih značajki koje predstavljaju fizikalno-kemijska svojstva vina.

Stupac u CSV-u	Opis mjerenja
fixed acidity	Nehlapiva kiselost
volatile acidity	Hlapiva kiselost
citric acid	Limunska kiselina
residual sugar	Ostatak šećera
chlorides	Kloridi
free sulfur dioxide	Slobodni sumporov dioksid
total sulfur dioxide	Ukupni sumporov dioksid
density	Gustoća
pH	pH vrijednost
sulphates	Sulfati
alcohol	Udio alkohola
Ciljna varijabla

Stupac quality predstavlja senzorsku ocjenu kvalitete vina na ljestvici od 0 do 10.

Za svaki uzorak konačna ocjena predstavlja medijan najmanje triju ocjena vinskih stručnjaka.

U skupu podataka očekuje se veća zastupljenost srednjih ocjena u odnosu na krajnje ocjene. Takvu raspodjelu provjerit ćemo tijekom eksploratorne analize podataka (EDA).

Spajanje podataka

Prilikom spajanja datoteka za crno i bijelo vino dodat ćemo novu značajku wine_type, koja označava vrstu vina.

Vrijednosti novog stupca bit će:

crno – crno vino
bijelo – bijelo vino

Na taj način dobit ćemo jedinstven skup podataka koji sadrži ukupno 6.497 uzoraka i 12 ulaznih značajki.

Cilj projekta

Glavni cilj projekta je istražiti može li se kvaliteta vina predvidjeti na temelju njegovih fizikalno-kemijskih svojstava.

Posebno ćemo ispitati poboljšava li uključivanje značajke wine_type, odnosno informacije o vrsti vina, točnost predviđanja kvalitete.

U sklopu projekta provest ćemo eksploratornu analizu podataka, pripremu podataka i izgradnju modela strojnog učenja za predviđanje kvalitete vina.

Literatura

Cortez, P., Cerdeira, A., Almeida, F., Matos, T. i Reis, J. (2009). Modeling wine preferences by data mining from physicochemical properties. Decision Support Systems, 47(4), 547–553.

https://doi.org/10.1016/j.dss.2009.05.016

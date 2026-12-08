# UUPZ-Projekt

# Wine Quality – Analiza kvalitete vina

## 1. Skup podataka

U projektu koristimo skup podataka **Wine Quality** iz repozitorija [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/186/wine+quality).

Podaci se odnose na crno i bijelo vino **Vinho Verde** sa sjevera Portugala. Svaki redak u skupu podataka predstavlja jedan uzorak vina.

Skup podataka sastoji se od dvije datoteke:

| Datoteka | Vrsta vina | Broj uzoraka |
|---|---|---:|
| `winequality-red.csv` | Crno vino | 1.599 |
| `winequality-white.csv` | Bijelo vino | 4.898 |
| **Ukupno** | **Crno i bijelo vino** | **6.497** |

## 2. Fizikalno-kemijska mjerenja

Svaka datoteka sadrži **11 ulaznih značajki** koje predstavljaju fizikalno-kemijska svojstva vina.

| Stupac u CSV-u | Opis mjerenja |
|---|---|
| `fixed acidity` | Nehlapiva kiselost |
| `volatile acidity` | Hlapiva kiselost |
| `citric acid` | Limunska kiselina |
| `residual sugar` | Ostatak šećera |
| `chlorides` | Kloridi |
| `free sulfur dioxide` | Slobodni sumporov dioksid |
| `total sulfur dioxide` | Ukupni sumporov dioksid |
| `density` | Gustoća |
| `pH` | pH vrijednost |
| `sulphates` | Sulfati |
| `alcohol` | Udio alkohola |

## 3. Ciljna varijabla

Stupac **`quality`** predstavlja senzorsku ocjenu kvalitete vina na ljestvici od **0 do 10**.

Za svaki uzorak konačna ocjena predstavlja medijan najmanje triju ocjena vinskih stručnjaka.

U skupu podataka očekuje se veća zastupljenost srednjih ocjena u odnosu na krajnje ocjene. Takvu raspodjelu provjerit ćemo tijekom **eksploratorne analize podataka (EDA)**.

## 4. Spajanje podataka

Prilikom spajanja datoteka za crno i bijelo vino dodat ćemo novu značajku **`wine_type`**, koja označava vrstu vina.

Vrijednosti novog stupca bit će:

- `crno` – crno vino
- `bijelo` – bijelo vino

Na taj način dobit ćemo jedinstven skup podataka koji sadrži ukupno **6.497 uzoraka**, 11 fizikalno-kemijskih značajki i jednu dodatnu značajku koja označava vrstu vina.

## 5. Cilj projekta

Glavni cilj projekta je istražiti može li se **kvaliteta vina predvidjeti na temelju njegovih fizikalno-kemijskih svojstava**.

Posebno ćemo ispitati poboljšava li uključivanje značajke `wine_type`, odnosno informacije o vrsti vina, točnost predviđanja kvalitete.

U sklopu projekta provest ćemo:

- Eksploratornu analizu podataka (EDA).
- Analizu raspodjele i odnosa između značajki.
- Pripremu i obradu podataka.
- Izgradnju modela strojnog učenja.
- Evaluaciju uspješnosti modela u predviđanju kvalitete vina.

## 6. Literatura

Cortez, P., Cerdeira, A., Almeida, F., Matos, T. i Reis, J. (2009). *Modeling wine preferences by data mining from physicochemical properties*. **Decision Support Systems, 47**(4), 547–553.

https://doi.org/10.1016/j.dss.2009.05.016

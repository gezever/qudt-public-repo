# Eenheidsconversie in QUDT

## 1. Het principe: omrekenen via SI

QUDT legt geen factor vast tussen elk paar eenheden. Elke eenheid krijgt één factor ten opzichte van de **coherente SI-eenheid** van haar grootheid. Die SI-eenheid dient als tussenstap.

De eigenschappen staan in `src/main/rdf/vocab/unit/VOCAB_QUDT-UNITS-ALL.ttl`:

| Eigenschap | Betekenis |
|---|---|
| `qudt:conversionMultiplier` | Hoeveel SI-eenheden in 1 van deze eenheid zitten (`xsd:decimal`, veel cijfers) |
| `qudt:conversionMultiplierSN` | Dezelfde waarde in wetenschappelijke notatie. Een SHACL-regel controleert dat beide overeenkomen. |
| `qudt:conversionOffset` | Een verschuiving, alleen nodig voor temperatuurschalen (°C, °F) |

### Naar SI

```
waarde_SI = (waarde + conversionOffset) × conversionMultiplier
```

### Van SI terug

```
waarde = waarde_SI / conversionMultiplier − conversionOffset
```

### Van eenheid A naar eenheid B

Dit kan alleen als A en B dezelfde `qudt:hasDimensionVector` hebben.

```
waarde_B = (waarde_A + offset_A) × mult_A / mult_B − offset_B
```

Zonder offsets is de omrekenfactor gewoon `mult_A / mult_B`.

### Voorbeelden uit de repo

```turtle
unit:KiloM-PER-HR
  qudt:conversionMultiplier 0.2777777777777777777777777777777778 .   # 1000/3600 m/s

unit:DEG_F
  qudt:conversionMultiplier 0.5555555555555555555555555555555556 ;   # 5/9
  qudt:conversionOffset 459.67 ;
  qudt:scalingOf unit:K .
```

- 90 km/h × 0,2777… = **25 m/s**
- 32 °F → (32 + 459,67) × 5/9 = **273,15 K**

## 2. Hoe worden de factoren afgeleid en gecontroleerd?

- **`qudt:scalingOf`** zegt van welke eenheid een eenheid een geschaalde versie is. `unit:KiloM` is bijvoorbeeld een scalingOf `unit:M` met factor 1000.
- **`qudt:hasFactorUnit`** beschrijft hoe een samengestelde eenheid is opgebouwd uit andere eenheden. Elke factor is een blank node met `qudt:hasUnit` en `qudt:exponent`, bijvoorbeeld km¹ · h⁻¹. Niet elke samengestelde eenheid heeft die factoren al ingevuld. De multiplier moet gelijk zijn aan het product van (multiplier van de factor)^exponent.
- De QA-tests in `src/main/rdf/validation/COLLECTION_QUDT_QA_TESTS_ALL.ttl` controleren dit. Ze melden onder andere een multiplier die niet te verklaren is via `hasFactorUnit` of `scalingOf`.
- **Speciale waarden:**
  - `1.0` betekent dat het de SI- of coherente eenheid zelf is.
  - `0.0` betekent dat de eenheid niet om te rekenen is (logaritmische of willekeurige eenheden). Eenheden die daarvan zijn afgeleid, zijn ook niet om te rekenen.

## 3. Hoe herken je de standaard (referentie-)eenheid?

Er is geen eigenschap zoals "standaardeenheid van grootheid X". Je herkent de referentie-eenheid aan deze kenmerken:

1. **`qudt:conversionMultiplier 1.0`** en geen offset, of een offset van 0.
2. **SI-basiseenheden** staan op het systeem zelf, in `src/main/rdf/vocab/systems/VOCAB_QUDT-SYSTEM-OF-UNITS-ALL.ttl`:
   ```turtle
   sou:SI qudt:hasBaseUnit unit:A, unit:CD, unit:K, unit:KiloGM, unit:M, unit:MOL, unit:SEC, unit:UNITLESS .
   ```
   Let op: voor massa is dat **`unit:KiloGM`** en niet `unit:GM`. Gram heeft multiplier 0.001.
3. **Afgeleide coherente eenheden** kunnen `qudt:derivedCoherentUnitOfSystem sou:SI` hebben. Dat is niet volledig ingevuld, dus gebruik het niet als enig criterium.

De koppeling loopt van eenheid naar grootheid via `qudt:unitForQuantityKind`. Sommige eenheden gebruiken `qudt:categorizedByQuantityKind`. Beide zijn subproperties van `qudt:hasQuantityKind`, maar in de bronbestanden staat bijna altijd de subproperty. Zonder RDFS-inferentie vind je met alleen `qudt:hasQuantityKind` dus weinig. Deze query geeft de referentie-eenheid per grootheid:

```sparql
PREFIX qudt: <http://qudt.org/schema/qudt/>
PREFIX sou:  <http://qudt.org/vocab/sou/>

SELECT ?qk ?unit WHERE {
  ?unit a qudt:Unit ;
        qudt:unitForQuantityKind ?qk ;
        qudt:conversionMultiplier ?m ;
        qudt:applicableSystem sou:SI .
  FILTER(?m = 1.0)
  FILTER NOT EXISTS { ?unit qudt:conversionOffset ?o . FILTER(?o != 0.0) }
}
```

### Valkuilen

- **Meerdere kandidaten.** Energie heeft bijvoorbeeld `J`, `N-M` en `W-SEC`, en dimensieloze grootheden hebben `UNITLESS`, `RAD`, `SR` enzovoort. Ze hebben allemaal multiplier 1, dus voor omrekenen maakt de keuze niet uit.
- **`0.0`** betekent dat de eenheid niet om te rekenen is, niet dat het de referentie-eenheid is.
- **Ontbrekende koppeling.** Vind je voor een grootheid geen eenheid met multiplier 1, dan is dat waarschijnlijk een gat in de data.

## 4. Uitgewerkt voorbeeld: kilogram per jaar naar gram per dag

Een typische vraag uit emissie- of verbruiksdata: een bedrijf stoot **250 kg/jaar** uit. Hoeveel is dat in **g/dag**?

### De eenheden in Turtle

Uit `VOCAB_QUDT-UNITS-ALL.ttl`, ingekort tot de eigenschappen die voor de conversie tellen:

```turtle
unit:KiloGM-PER-YR
  a qudt:Unit ;
  qudt:conversionMultiplier 0.00000003168808781402895023702689684893655 ;
  qudt:conversionMultiplierSN 3.168808781402895023702689684893655E-8 ;
  qudt:hasDimensionVector qkdv:A0E0L0I0M1H0T-1D0 ;
  qudt:unitForQuantityKind quantitykind:MassFlowRate .

unit:GM-PER-DAY
  a qudt:Unit ;
  qudt:conversionMultiplier 0.00000001157407407407407407407407407407407 ;
  qudt:conversionMultiplierSN 1.157407407407407407407407407407407E-8 ;
  qudt:hasDimensionVector qkdv:A0E0L0I0M1H0T-1D0 ;
  qudt:unitForQuantityKind quantitykind:MassFlowRate .
```

Beide multipliers zijn relatief ten opzichte van de SI-eenheid `unit:KiloGM-PER-SEC`:

```turtle
unit:KiloGM-PER-SEC
  a qudt:DerivedUnit, qudt:Unit ;
  qudt:conversionMultiplier 1.0 ;
  qudt:derivedCoherentUnitOfSystem sou:SI ;
  qudt:hasDimensionVector qkdv:A0E0L0I0M1H0T-1D0 ;
  qudt:unitForQuantityKind quantitykind:MassFlowRate .
```

De tijdseenheden waarop ze steunen:

```turtle
unit:YR
  qudt:conversionMultiplier 31557600.0 ;   # 365,25 × 86400 s (Juliaans jaar)
  qudt:scalingOf unit:SEC .

unit:DAY
  qudt:conversionMultiplier 86400.0 ;      # 24 × 3600 s
  qudt:scalingOf unit:SEC .
```

Een gemeten waarde in die eenheid noteer je zo:

```turtle
@prefix ex:   <http://example.org/> .
@prefix qudt: <http://qudt.org/schema/qudt/> .
@prefix unit: <http://qudt.org/vocab/unit/> .

ex:uitstootFabriekA
  a qudt:QuantityValue ;
  qudt:numericValue 250.0 ;
  qudt:hasUnit unit:KiloGM-PER-YR .
```

### Stap voor stap

1. **Controleer de dimensie.** Beide eenheden hebben `qkdv:A0E0L0I0M1H0T-1D0` (massa¹ · tijd⁻¹). Omrekenen mag dus.
2. **Waar komen de multipliers vandaan?**
   - kg/jaar: 1 kg / 31 557 600 s = **3,1688…×10⁻⁸ kg/s**
   - g/dag: 0,001 kg / 86 400 s = **1,1574…×10⁻⁸ kg/s**
3. **Factor van A naar B:** `mult_A / mult_B` = 3,1688…×10⁻⁸ / 1,1574…×10⁻⁸ = 1000 / 365,25 ≈ **2,737851**
4. **Toepassen:** 250 kg/jaar × 2,737851 ≈ **684,46 g/dag**

Controle met boerenverstand: 250 kg = 250 000 g, gedeeld door 365,25 dagen ≈ 684 g per dag.

> **Let op:** `unit:YR` is een **Juliaans jaar van 365,25 dagen**, geen kalenderjaar van 365 dagen. Met 365 dagen kom je op 2,739726 (684,93 g/dag). Dat is 0,07 % verschil. Meestal is dat te verwaarlozen, maar het kan net een validatietest laten falen.

### SPARQL: de conversie laten uitrekenen

Deze query haalt beide multipliers op, controleert of de dimensievector gelijk is en rekent de waarde om. Offsets worden meegenomen als ze er zijn (hier zijn ze 0), zodat je dezelfde query ook voor temperaturen kunt gebruiken.

```sparql
PREFIX qudt: <http://qudt.org/schema/qudt/>
PREFIX unit: <http://qudt.org/vocab/unit/>

SELECT ?waarde ?van ?naar ?factor ?resultaat WHERE {
  VALUES (?van ?naar ?waarde) {
    (unit:KiloGM-PER-YR unit:GM-PER-DAY 250.0)
  }

  # Zelfde dimensievector = omrekenbaar
  ?van  qudt:conversionMultiplier ?mVan ;
        qudt:hasDimensionVector   ?dim .
  ?naar qudt:conversionMultiplier ?mNaar ;
        qudt:hasDimensionVector   ?dim .

  OPTIONAL { ?van  qudt:conversionOffset ?oVanRaw }
  OPTIONAL { ?naar qudt:conversionOffset ?oNaarRaw }
  BIND(COALESCE(?oVanRaw,  0.0) AS ?oVan)
  BIND(COALESCE(?oNaarRaw, 0.0) AS ?oNaar)

  # Multiplier 0 = niet omrekenbaar
  FILTER(?mVan != 0.0 && ?mNaar != 0.0)

  BIND(?mVan / ?mNaar AS ?factor)
  BIND((?waarde + ?oVan) * ?mVan / ?mNaar - ?oNaar AS ?resultaat)
}
```

Verwacht resultaat: `?factor` ≈ 2,737851 en `?resultaat` ≈ 684,46. Geeft de query **geen rij** terug, dan verschilt de dimensievector en kun je de eenheden niet in elkaar omrekenen.

> Delingen van `xsd:decimal` worden per SPARQL-engine (Jena, RDF4J, GraphDB…) op een ander aantal cijfers afgerond. De laatste decimalen kunnen dus verschillen.

### SPARQL: in welke eenheden kan ik kg/jaar nog uitdrukken?

Deze variant zoekt alle eenheden met dezelfde dimensie en geeft de factor vanaf `unit:KiloGM-PER-YR`:

```sparql
PREFIX qudt: <http://qudt.org/schema/qudt/>
PREFIX unit: <http://qudt.org/vocab/unit/>

SELECT ?naar ?factor WHERE {
  unit:KiloGM-PER-YR qudt:conversionMultiplier ?mVan ;
                     qudt:hasDimensionVector   ?dim .
  ?naar a qudt:Unit ;
        qudt:hasDimensionVector   ?dim ;
        qudt:conversionMultiplier ?mNaar .
  FILTER(?mNaar != 0.0)
  FILTER NOT EXISTS { ?naar qudt:deprecated true }
  BIND(?mVan / ?mNaar AS ?factor)
}
ORDER BY ?factor
```

In de lijst staan onder andere `unit:GM-PER-DAY`, `unit:KiloGM-PER-DAY`, `unit:TONNE-PER-YR` en `unit:KiloGM-PER-SEC`. Let op: ook eenheden voor andere grootheden met dezelfde dimensie verschijnen. Wil je alleen massadebiet, voeg dan `?naar qudt:unitForQuantityKind quantitykind:MassFlowRate .` toe.

## 5. Oefeningen

Gebruik de multipliers uit de tabel. Ze komen uit `VOCAB_QUDT-UNITS-ALL.ttl`.

| Eenheid | conversionMultiplier | conversionOffset | SI-eenheid |
|---|---|---|---|
| `unit:FT` | 0.3048 | | m |
| `unit:IN` | 0.0254 | | m |
| `unit:LB` | 0.45359237 | | kg |
| `unit:KiloM-PER-HR` | 0.2777… (1000/3600) | | m/s |
| `unit:MI-PER-HR` | 0.44704 | | m/s |
| `unit:BAR` | 100000.0 | | Pa |
| `unit:PSI` | 6894.757293168… | | Pa |
| `unit:DEG_C` | 1.0 | 273.15 | K |
| `unit:DEG_F` | 0.5555… (5/9) | 459.67 | K |
| `unit:KiloW-HR` | 3600000.0 | | J |
| `unit:BTU_IT` | 1055.05585262 | | J |
| `unit:CAL_TH` | 4.184 | | J |
| `unit:L` | 0.001 | | m³ |
| `unit:GAL_US` | 0.003785411784 | | m³ |

### Oefening 1: lengte
Reken **5 ft** om naar meter.

### Oefening 2: massa
Reken **150 lb** om naar kilogram.

### Oefening 3: snelheid (A → B zonder offset)
Reken **120 km/h** om naar mph.

### Oefening 4: druk
Reken **2,5 bar** om naar psi.

### Oefening 5: temperatuur (met offsets)
Reken **37 °C** om naar °F.

### Oefening 6: temperatuur
Reken **−40 °F** om naar °C. Wat valt op?

### Oefening 7: energie
Hoeveel **BTU (IT)** is **1 kWh**?

### Oefening 8: volume
Reken **10 US gallon** om naar liter.

### Oefening 9: multiplier afleiden uit factor units
`unit:KiloM-PER-HR` is opgebouwd uit `unit:KiloM` (exponent 1) en `unit:HR` (exponent −1). Toon aan dat de multiplier 0,2777… is.

### Oefening 10: valkuil
Een temperatuur**verschil** van 10 °C: hoeveel °F is dat? Waarom geeft de formule met offset hier een fout antwoord?

### Oefening 11: massadebiet
Een waterzuivering loost **3 ton per jaar** stikstof (`unit:TONNE-PER-YR`). Hoeveel **gram per dag** is dat? Hoeveel scheelt het als je (fout) met een jaar van 365 dagen rekent?

## 6. Oplossingen

<details>
<summary>Klik om de oplossingen te tonen</summary>

**1.** 5 × 0,3048 = **1,524 m**

**2.** 150 × 0,45359237 = **68,0388555 kg**

**3.** 120 × (1000/3600) / 0,44704 = 33,333… / 0,44704 ≈ **74,565 mph**

**4.** 2,5 × 100000 = 250000 Pa. Dan 250000 / 6894,7573 ≈ **36,259 psi**

**5.** Naar SI: (37 + 273,15) × 1 = 310,15 K. Naar °F: 310,15 / (5/9) − 459,67 = 558,27 − 459,67 = **98,6 °F**

**6.** Naar SI: (−40 + 459,67) × 5/9 = 233,15 K. Naar °C: 233,15 / 1 − 273,15 = **−40 °C**. Op −40 zijn beide schalen gelijk.

**7.** 3600000 / 1055,05585262 ≈ **3412,14 BTU_IT**

**8.** 10 × 0,003785411784 / 0,001 = **37,854 L**

**9.** De multiplier van `KiloM` is 1000 en die van `HR` is 3600. Dan 1000¹ × 3600⁻¹ = 1000/3600 = **0,2777…** Dit is precies wat de QA-tests controleren.

**10.** Een verschil heeft geen offset nodig: 10 × 1 / (5/9) = **18 °F**. Met de offsetformule krijg je (10 + 273,15) / (5/9) − 459,67 = 50 °F. Dat is de *temperatuur* 10 °C, niet het verschil. In QUDT hebben temperatuurverschillen daarom eigen grootheden, zoals `quantitykind:TemperatureDifference`. Kijk bij omrekenen altijd of het om een absolute waarde of om een verschil gaat.

**11.** 1 ton = 1000 kg, dus de multiplier van `TONNE-PER-YR` is 1000 / 31 557 600 ≈ 3,1688×10⁻⁵. Dan 3 × 3,1688×10⁻⁵ / 1,1574×10⁻⁸ = 3 000 000 / 365,25 ≈ **8213,55 g/dag**. Met 365 dagen krijg je 8219,18 g/dag, dus ongeveer 5,6 g/dag of 0,07 % te veel.

</details>

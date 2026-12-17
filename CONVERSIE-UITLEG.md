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
- **`qudt:factorUnit`** beschrijft hoe een samengestelde eenheid is opgebouwd uit andere eenheden met exponenten, bijvoorbeeld km¹ · h⁻¹. De multiplier moet gelijk zijn aan het product van (multiplier van de factor)^exponent.
- De QA-tests in `src/main/rdf/validation/COLLECTION_QUDT_QA_TESTS_ALL.ttl` controleren dit. Ze melden onder andere een multiplier die niet te verklaren is via `factorUnit` of `scalingOf`.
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

De koppeling loopt van eenheid naar grootheid via `qudt:hasQuantityKind`. Deze query geeft de referentie-eenheid per grootheid:

```sparql
PREFIX qudt: <http://qudt.org/schema/qudt/>
PREFIX sou:  <http://qudt.org/vocab/sou/>

SELECT ?qk ?unit WHERE {
  ?unit a qudt:Unit ;
        qudt:hasQuantityKind ?qk ;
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

## 4. Oefeningen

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

### Oefening 9: multiplier afleiden uit `factorUnit`
`unit:KiloM-PER-HR` heeft de factor units `unit:KiloM` (exponent 1) en `unit:HR` (exponent −1). Toon aan dat de multiplier 0,2777… is.

### Oefening 10: valkuil
Een temperatuur**verschil** van 10 °C: hoeveel °F is dat? Waarom geeft de formule met offset hier een fout antwoord?

## 5. Oplossingen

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

</details>

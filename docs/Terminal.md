# TerminalsModel — README

Questo repository contiene uno script Python che replica un componente relativo a un “**distribution header** / collettore di distribuzione**” per impianti idronici (acqua), calcolando la **potenza termica distribuita** a partire da:
- temperatura di mandata/ritorno (o ingresso/uscita),
- portata volumetrica,
- proprietà del fluido (densità e calore specifico),
- stato di abilitazione ON/OFF.

L’obiettivo principale è ottenere **P_d** (kW), con segno:
- **P_d > 0** ⇒ riscaldamento (T_in > T_out)
- **P_d < 0** ⇒ raffrescamento (T_in < T_out)
- **P_d = 0** ⇒ quando `ON_OFF` è `False`

---

## Contenuto dello script

Lo script definisce:

1. **Dataclass di parametri**: `TerminalsParams`  
2. **Dataclass di input BMS**: `TerminalsInputs`  
3. **Dataclass di output**: `TerminalsOutputs`  
4. **Modello di calcolo**: `TerminalsModel` con metodo `compute()`  
5. **Funzione demo**: `_example()` che esegue 3 casi (heating, cooling, OFF)

---

## Unità di misura (importantissimo)

### Parametri fluido (default acqua)
- `rho` = **1000.0 kg/m³** (densità)
- `cp` = **4186.0 J/(kg·K)** (calore specifico)

### Input (BMS)
- `T_in`, `T_out`: Temperatura di mandata e ritorno del fluido in **°C**
- `Q`: portata del fluido **l/h** (litri/ora)
- `W_p`: **W** (potenza elettrica pompa) — solo diagnostica/debug
- `W_v`: **W** (potenza elettrica terminale/valvola/fancoil) — solo diagnostica/debug
- `ON_OFF`: quando il dispositivo è acceso o spento **boolean**

### Output
- `P_d`: **kW** (potenza termica distribuita; segno +/− come sotto)
- `warnings`: lista di stringhe (controlli di plausibilità)
- `debug`: dizionario con valori intermedi (unità SI)

---

## Formule fisiche usate 

Lo script implementa la classica equazione della potenza termica in un circuito idronico:

### 1) Conversione della portata da l/h a m³/s
**Perché:** le formule SI richiedono m³/s.

- 1 litro = 1e-3 m³  
- 1 ora = 3600 s  

Quindi:

$$
Q_{m^3/s} = \frac{Q_{l/h}}{3\,600\,000}
$$

Nello script:
```python
Q_m3s = u.Q / 3_600_000.0
```

---

### 2) Dalla portata volumetrica alla portata massica
Relazione fondamentale:

$$
\dot{m} = \rho \cdot \dot{V}
$$

dove:
- $\dot{m}$ = portata massica **kg/s**
- $\rho$ = densità **kg/m³**
- $\dot{V}$ = portata volumetrica **m³/s**

Nello script:
```python
m_flow = Q_m3s * p.rho
```

---

### 3) Salto termico
$$
\Delta T = T_{in} - T_{out}
$$


Nello script:
```python
DeltaT = u.T_in - u.T_out
```

---

### 4) Potenza termica trasportata dal fluido
Formula base di scambio termico in regime stazionario:

$$
P_{th} = \dot{m} \cdot c_p \cdot \Delta T
$$

dove:
- $P_{th}$ in **W**
- $\dot{m}$ in **kg/s**
- $c_p$ in **J/(kg·K)**
- $\Delta T$ in **K**

Nello script:
```python
P_thermal_W = m_flow * p.cp * DeltaT
```

---

### 5) Conversione W → kW e logica ON/OFF
$$
P_{d,kW} =
\begin{cases}
\frac{P_{th}}{1000} & \text{se ON\_OFF = True}\\
0 & \text{se ON\_OFF = False}
\end{cases}
$$

Nello script:
```python
P_d_kW = (P_thermal_W / 1000.0) if u.ON_OFF else 0.0
```

---

## Cosa fa lo script passo-passo (esecuzione “runtime”)

### A) Definizione dei parametri: `TerminalsParams`
```python
@dataclass
class TerminalsParams:
    rho: float = 1000.0
    cp: float = 4186.0
    T_min_c: float = -10.0
    T_max_c: float = 120.0
    Q_min_lph: float = 0.0
    Q_max_lph: float = 1_000_000.0
```

- Imposta proprietà acqua (`rho`, `cp`)
- Definisce limiti “di buon senso” per temperature e portata  
  **Nota:** questi limiti generano **warning** (o errori se `strict=True`), ma non modificano il calcolo.

---

### B) Definizione degli input: `TerminalsInputs`
```python
@dataclass
class TerminalsInputs:
    ON_OFF: bool
    T_in: float
    T_out: float
    Q: float
    W_p: float = 0.0
    W_v: float = 0.0
```

- Dati che arrivano tipicamente da un BMS/SCADA o da una simulazione.
- `W_p` e `W_v` sono acquisiti ma **non entrano** nella formula di `P_d`.

---

### C) Definizione degli output: `TerminalsOutputs`
```python
@dataclass
class TerminalsOutputs:
    P_d: float
    warnings: list[str]
    debug: Dict[str, float]
```

- `P_d` è il risultato principale
- `warnings` serve per diagnostica e data quality
- `debug` contiene tutti gli intermedi (utili per audit e troubleshooting)

---

### D) Il modello: `TerminalsModel`

#### D1) Costruttore `__init__`
```python
def __init__(..., strict: bool = False):
    self.p = params or TerminalsParams()
    self.strict = strict
```
- Se non passi parametri, usa i default (acqua).
- `strict=False`: genera warning invece di errori.
- `strict=True`: qualsiasi anomalia controllata → `ValueError`.

#### D2) Helper `_warn_or_raise`
```python
@staticmethod
def _warn_or_raise(warnings, msg, strict):
    if strict:
        raise ValueError(msg)
    warnings.append(msg)
```
- Centralizza la gestione warning vs eccezioni.

---

### E) Il motore: `compute(self, u: TerminalsInputs)`

#### E1) Inizializza contenitori
```python
warnings: list[str] = []
dbg: Dict[str, float] = {}
```

#### E2) Controlli di plausibilità (soft)
Esegue check su:
- `T_in` e `T_out` tra `T_min_c` e `T_max_c`
- `Q` tra `Q_min_lph` e `Q_max_lph`
- `Q >= 0` (una portata negativa è “non fisica” nel modello)

Esempio:
```python
if not (p.T_min_c <= u.T_in <= p.T_max_c):
    self._warn_or_raise(...)
```

**Importante:** questi controlli NON cambiano la potenza calcolata, a meno che `strict=True` (in quel caso interrompono tutto).

#### E3) Equazioni principali
1. `Q_m3s = Q / 3_600_000.0`
2. `m_flow = Q_m3s * rho`
3. `DeltaT = T_in - T_out`
4. `P_thermal_W = m_flow * cp * DeltaT`
5. `P_d_kW = P_thermal_W/1000 if ON else 0`

#### E4) Popola `debug`
```python
dbg.update(
    Q_lph=float(u.Q),
    Q_m3s=float(Q_m3s),
    m_flow_kgps=float(m_flow),
    DeltaT_K=float(DeltaT),
    P_thermal_W=float(P_thermal_W),
    W_p_W=float(u.W_p),
    W_v_W=float(u.W_v),
)
```
Quindi puoi sempre ricostruire:
- conversioni,
- portata massica,
- salto termico,
- potenza in W,
- consumi elettrici misurati (non usati nel calcolo).

#### E5) Ritorna l’output
```python
return TerminalsOutputs(P_d=float(P_d_kW), warnings=warnings, debug=dbg)
```

---

## Esempi inclusi nello script (`_example()`)

La funzione `_example()` crea un modello e calcola tre casi:

### 1) Heating (T_in > T_out)
```python
T_in=45.0, T_out=40.0, Q=15000.0 l/h, ON_OFF=True
```
- ΔT = +5 K ⇒ potenza positiva (riscaldamento)

### 2) Cooling (T_in < T_out)
```python
T_in=7.0, T_out=12.0, Q=18000.0 l/h, ON_OFF=True
```
- ΔT = −5 K ⇒ potenza negativa (raffrescamento)

### 3) OFF
```python
ON_OFF=False
```
- Potenza forzata a 0 kW anche se le temperature e la portata suggerirebbero un trasferimento termico.

---

## Note ingegneristiche 

- La scelta $\Delta T = T_{in} - T_{out}$ implica:
  - **heating:** il fluido cede calore → si raffredda → $T_{in} > T_{out}$ → ΔT>0 → P>0
  - **cooling:** il fluido assorbe calore → si scalda → $T_{in} < T_{out}$ → ΔT<0 → P<0

---

## Esecuzione

Lo script esegue `_example()` se lanciato direttamente:

```bash
python your_script.py
```

Output atteso:
- Stampa la potenza `P_d` in kW
- Stampa eventuali warning
- Stampa (per il primo esempio) i dettagli `debug`

---

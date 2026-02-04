# Enhanced Terminals Model (HVAC Hydronic Header) — README

Questo repository/script implementa un **modello di “Terminals”** (collettore/linea di distribuzione verso terminali idronici: fan-coil, radiatori, pannelli radianti) con:

- **calcolo della potenza termica** scambiata lato acqua (kW),
- **proprietà del fluido** dipendenti dalla temperatura e dalla % di glicole,
- **validazioni fisiche** (limiti e coerenza heating/cooling),
- **diagnostica guasti sensori** (pattern tipici BMS),
- stima **perdite di distribuzione**, **efficienza pompa** e **COP di sistema** lato terminali,
- output “debug” con variabili intermedie.

---

## 1) Contesto fisico (cosa rappresenta)

Il modello descrive un tratto di impianto idronico semplificato:

- una **mandata** (supply) a temperatura `T_in`,
- un **ritorno** (return) a temperatura `T_out`,
- una **portata volumetrica** `Q` (misurata tipicamente da flussimetro),
- consumi elettrici locali:
  - `W_p` (pompa di circuito o pompa dedicata),
  - `W_v` (ventilatori fan-coil, valvole/attuatori, ecc.),
- opzionalmente una temperatura ambiente `T_ambient` per stimare **perdite termiche della distribuzione**.

Dal punto di vista energetico, la potenza lato acqua si basa sul bilancio:

\[
P_{th} = \dot{m}\, c_p \, (T_{in}-T_{out})
\]

dove:
- \(\dot{m}\) è la portata massica [kg/s],
- \(c_p\) è il calore specifico [J/(kg·K)],
- \((T_{in}-T_{out})\) è il salto termico [K].

> Nota segno: con la definizione \(\Delta T = T_{in}-T_{out}\):
> - **heating** ⇒ \(T_{in} > T_{out}\) ⇒ \(P_{th} > 0\)
> - **cooling** ⇒ \(T_{in} < T_{out}\) ⇒ \(P_{th} < 0\)

---

## 2) Struttura dello script (moduli logici)

Lo script è diviso in 5 blocchi:

1. **Proprietà del fluido**
   - `water_density_kgm3(T_c, glycol_percent)`
   - `water_specific_heat_jkgk(T_c, glycol_percent)`
   - `water_kinematic_viscosity_m2s(T_c)` *(attualmente non usata nel calcolo principale, ma pronta per estensioni)*

2. **Validazioni fisiche e diagnostica**
   - `validate_temperature_consistency(...)`
   - `validate_flow_rate(...)`
   - `detect_sensor_faults(...)`
   - `PhysicalValidationError`

3. **Data classes**
   - `TerminalsParams` (parametri/limiti)
   - `TerminalsInputs` (input da BMS)
   - `TerminalsOutputs` (output + diagnostica)

4. **Motore di calcolo**
   - `TerminalsModel.compute(inputs)`

5. **Esempi**
   - `_example()` (5 scenari dimostrativi)

---

## 3) Tipologia di collegamenti e variabili (schema impiantistico)

### 3.1 Schema fisico (idraulico + misure)

```text
            (Mandata / Supply)                         (Ritorno / Return)
      ┌──────────────────────────┐                ┌──────────────────────────┐
      │  Sensore T_in  [°C]      │                │  Sensore T_out [°C]      │
      └─────────────┬────────────┘                └─────────────┬────────────┘
                    │                                           │
                    │                                           │
                    │          ┌──────────────────────┐         │
                    ├─────────▶│  Terminali idronici   │─────────┤
                    │          │ (fan-coil/radiatori)  │         │
                    │          └──────────────────────┘         │
                    │                                           │
      ┌─────────────▼────────────┐                ┌─────────────▼────────────┐
      │  Misura portata Q [l/h]   │                │  (linea ritorno)          │
      └──────────────────────────┘                └──────────────────────────┘

  Elettrico (consumi locali):
    W_p [W] = potenza elettrica pompa
    W_v [W] = potenza elettrica terminali (ventilatori/valvole)

  Ambiente (opzionale per perdite):
    T_ambient [°C] = temperatura ambiente locale tubazioni/locale tecnico
```

### 3.2 Grafo delle dipendenze (variabili → risultati)

```text
Inputs (BMS)
  ├─ ON_OFF
  ├─ T_in, T_out
  ├─ Q [l/h]
  ├─ W_p, W_v
  └─ T_ambient (opzionale)
        │
        ▼
Parametri (TerminalsParams)
  ├─ mode (auto/heating/cooling)
  ├─ limiti T e Q
  ├─ glycol_percent
  ├─ enable_distribution_losses, loss_factor
  ├─ enable_pump_efficiency
  └─ enable_terminal_efficiency
        │
        ▼
Calcoli intermedi
  ├─ mode = f(T_in, T_out, params.mode)
  ├─ T_avg = (T_in + T_out)/2
  ├─ rho = f(T_avg, glycol_percent)
  ├─ cp  = f(T_avg, glycol_percent)
  ├─ Q_m3s = Q/3_600_000
  ├─ m_flow = Q_m3s * rho
  ├─ ΔT = T_in - T_out
  ├─ P_gross = m_flow * cp * ΔT
  ├─ P_loss  = f(P_gross, T_avg, T_ambient, loss_factor)   [se attivo]
  └─ P_net   = P_gross - |P_loss|
        │
        ▼
Outputs
  ├─ P_d [kW] = P_net/1000 (se ON_OFF altrimenti 0)
  ├─ distribution_efficiency
  ├─ pump_efficiency (stima)
  ├─ system_COP = |P_d|*1000 / (W_p + W_v)
  ├─ warnings (validazioni)
  ├─ sensor_faults (diagnostica)
  └─ debug (tutte le variabili intermedie utili)
```

---

## 4) Unità di misura e conversioni (fondamentali)

| Variabile | Significato | Unità |
|---|---|---|
| `T_in` | temperatura mandata | °C |
| `T_out` | temperatura ritorno | °C |
| `ΔT = T_in - T_out` | salto termico | K (numericamente uguale ai °C di differenza) |
| `Q` | portata volumetrica | l/h |
| `Q_m3s` | portata volumetrica | m³/s |
| `rho` | densità fluido | kg/m³ |
| `cp` | calore specifico | J/(kg·K) |
| `m_flow` | portata massica | kg/s |
| `P_thermal_*` | potenza termica | W |
| `P_d` | potenza termica netta | kW |
| `W_p`, `W_v` | potenze elettriche | W |

Conversione principale:
\[
Q_{m^3/s} = \frac{Q_{l/h}}{3{,}600{,}000}
\]
perché \(1\,l = 10^{-3}\,m^3\) e \(1\,h = 3600\,s\).

---

## 5) Dettaglio passo-passo del metodo `compute()`

### Step 0 — Reset stato
- Azzera `warnings`, `sensor_faults`, e inizializza `dbg`.

### Step 1 — Determinazione modalità operativa
Funzione `_determine_operating_mode(T_in, T_out)`:

- Se `params.mode != 'auto'`: usa la modalità forzata.
- Se `auto`:
  - se `|T_in - T_out| < 0.5 K` ⇒ `standby`
  - se `T_in - T_out > 0.5 K` ⇒ `heating`
  - altrimenti ⇒ `cooling`

Salva anche un flag numerico in `debug['mode']`:
- heating = 1, cooling = -1, standby = 0.

### Step 2 — Coerenza termica (warning)
`validate_temperature_consistency(T_in, T_out, mode, tolerance=delta_T_min)`:

- Heating: si aspetta ΔT positivo e ≥ tolleranza.
- Cooling: si aspetta ΔT negativo (o comunque coerente).
- Se `|ΔT| < 0.1 K` genera warning “ΔT troppo piccolo”.

### Step 3 — Check limiti operativi (solo se ON)
Se `ON_OFF=True`, `_check_operational_limits(...)` applica:
- limiti `T_in` per heating/cooling,
- limiti su ΔT massimo per heating/cooling,
- limiti su `T_out` (ritorno),
- limiti su portata (`Q_min_lph`, `Q_max_lph`).

### Step 4 — Proprietà del fluido (T media)
- `T_avg = (T_in + T_out)/2`
- `rho, cp = _get_fluid_properties(T_avg)`

### Step 5 — Potenza termica “gross”
- `Q_m3s = Q/3_600_000`
- `m_flow = Q_m3s * rho`
- `ΔT = T_in - T_out`
\[
P_{gross}[W] = \dot{m}\,c_p\,\Delta T
\]

### Step 6 — Perdite di distribuzione (opzionali)
Se attive e `T_ambient` presente:
- `P_loss = P_gross * loss_factor * (|T_avg - T_ambient|/50)`
- `P_net = P_gross - |P_loss|`
- `distribution_eff = P_net/|P_gross|`
Altrimenti: `P_loss=0`, `distribution_eff=1`.

### Step 7 — Output `P_d`
- ON ⇒ `P_d = P_net/1000` [kW]
- OFF ⇒ `P_d = 0`

### Step 8 — Efficienza pompa (stima)
Se attiva e `W_p > 10 W`:
- \(\Delta P\) stimato = 30 kPa
- `P_hydraulic = Q_m3s * 30000`
- `pump_eff = P_hydraulic / W_p` (clamp 0..1)

### Step 9 — COP di sistema lato terminali
Se attivo e `W_total = W_p + W_v > 10 W`:
\[
COP_{sys} = \frac{|P_d|\cdot 1000}{W_{total}}
\]

### Step 10 — Diagnostica guasti sensori
`detect_sensor_faults(...)` produce `sensor_faults` (es. ΔT~0 con portata alta).

### Step 11 — Validazione finale
Ricontrollo coerenza tra `P_d` e `P_expected` (errore >15% ⇒ warning).

---

## 6) Assunzioni e limiti (da tenere a mente)

1. **ρ e cp**: modelli semplificati (fit e interpolazioni lineari).
2. **Perdite distribuzione**: modello proporzionale, non un calcolo U·A.
3. **Efficienza pompa**: ΔP fissato (30 kPa) ⇒ indicatore diagnostico.
4. **COP**: COP locale terminali (non COP generazione).

---

## 7) Esecuzione esempi
Lo script include `_example()` con 5 scenari:
```bash
python terminals_model.py
```

---

## 8) Cheat sheet formule
- \(\Delta T = T_{in}-T_{out}\)
- \(Q_{m^3/s} = Q_{l/h}/3{,}600{,}000\)
- \(\dot{m} = \rho \, Q_{m^3/s}\)
- \(P_{gross}[W] = \dot{m}\,c_p\,\Delta T\)
- \(P_d[kW] = P_{net}/1000\)
- \(COP = |P_d|\cdot 1000 / (W_p+W_v)\)

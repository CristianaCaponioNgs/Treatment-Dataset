# 📘 README — Dataset COMPLETE (TREATMENT Clinical Trials)
**File di riferimento:** `dataset_COMPLETE_all_events.csv`  
**Periodo Coperto:** 7 luglio 2025 – 1 agosto 2025  
**Dispositivo:** Smart Box NGS  
**Identificativo:** CB:2D:E2:B3:91:7B  
**GRAI:** 10029  

---

## 📋 1. Overview
Questo dataset rappresenta **tutti** gli eventi raccolti durante il trial, includendo:
- Monitoraggio normale del trasporto  
- Allarmi e pre-allarmi di conservazione  
- Eventi di aderenza (aperture del contenitore)  
- Parametro comportamentale: **proximity**

---

## 📂 2. Struttura del Dataset
| Colonna | Descrizione |
|--------|-------------|
| message_id | ID univoco |
| device_identifier | MAC/BLE dispositivo |
| timestamp | Data/ora ISO |
| event_type | Categoria evento |
| temperature | Temperatura °C |
| humidity | Umidità % |
| proximity | Prossimità (0/1) |
| battery | Livello batteria |
| temp_exceeded | Superamento soglia temperatura |
| humidity_exceeded | Superamento soglia umidità |
| conservation_alarm | Allarme conservazione |
| conservation_pre_alarm | Pre-allarme |
| box_opened | True/False apertura |
| date | Giorno |

---

## 🔎 3. Statistiche Globali
**Righe totali:** 6.410

### Distribuzione eventi
- NORMAL_TRANSPORT_MONITORING: ~63%  
- TRANSPORT_CONSERVATION_ALARM: ~30%  
- TRANSPORT_CONSERVATION_PRE_ALARM: ~7%  
- ADHERENCE_NORMAL_OPENING e ADHERENCE_ANOMALOUS_OPENING ricavabili da proximity & box_opened

### Aperture (aderenza)
- `box_opened = True`  
- `proximity = 1` → apertura normale  
- `proximity = 0` → apertura anomala  

---

## 🧪 4. Logiche di rilevamento

### Conservazione
```
conservation_alarm = (temperature > 25.0) or (humidity > 70.0)
conservation_pre_alarm = (temperature > 23.75) or (humidity > 66.5)
```

### Aderenza
```
box_opened = True/False
proximity = 1 → normale
proximity = 0 → anomala
```

---

## 📊 5. Esempi Analitici

### Distribuzione eventi
```
df['event_type'].value_counts()
```

### Allarmi conservazione
```
df[df['conservation_alarm']]
```

### Analisi aderenza
```
openings = df[df['box_opened']]
normal = openings[openings['proximity'] == 1]
anomalous = openings[openings['proximity'] == 0]
```

---

## 🧬 6. Machine Learning

### Multi-classe (dataset completo)
```
X = df[['temperature', 'humidity', 'proximity', 'battery']]
y = df['event_type']
```

### Early-warning conservazione
```
X = df[['temperature', 'humidity']]
y = df['conservation_alarm']
```

### Aderenza – Anomaly Detection
```
X = df[['proximity', 'temperature', 'humidity']]
``` 

---

## 🔧 7. Note Tecniche
- humidity > 70% è parametro più critico  
- proximity è l’indicatore comportamentale per le aperture

---

## 🧾 8. Meta-Informazioni
Versione dataset: 2.0  
Data generazione README: 3 novembre 2025  
Progetto: TREATMENT  
File principale: dataset_COMPLETE_all_events.csv


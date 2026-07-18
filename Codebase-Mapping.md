# Codebase Mapping

How [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire) maps to Guide V1.00. This page is **project documentation**, not part of the manufacturer guide.

## Layers

```
Scrypted DeviceProvider (AprilairePlugin)
  ├── AprilaireThermostat / Humidifier / Dehumidifier / OutdoorThermometer
  └── AprilaireClient + AprilaireSocket
        └── FunctionalDomain*.ts
```

## Source files

| Concern | File |
|---------|------|
| TCP, CRC, enums, temperature codec, frame parse | `src/AprilaireClient.ts` |
| NACK | `src/BasePayloadResponse.ts` (`NackResponse`) |
| Control (2.x) | `src/FunctionalDomainControl.ts` |
| Scheduling (3.x) | `src/FunctionalDomainScheduling.ts` |
| Sensors (5.x) | `src/FunctionalDomainSensors.ts` |
| Status (7.x) COS / Sync | `src/FunctionalDomainStatus.ts` |
| Setup (1.x) partial | `src/FunctionalDomainSetup.ts` |
| Alerts (4.x) | `src/FunctionalDomainAlerts.ts` |
| Identification (8.x) | `src/FunctionalDomainIdentification.ts` |
| Lockout / Messaging / Display | stubs |
| Multi-stat ODT & hold broadcast | `src/AprilairePlugin.ts` |
| Protocol unit tests | `tests/` (`npm test`) |

## Guide coverage in this repo

| Guide area | Status |
|------------|--------|
| Frame, CRC, actions | Implemented |
| Temperature encode/decode | Implemented |
| 2.1, 2.3, 2.4, 2.7 | Implemented |
| 2.5, 2.6 | Response parse only |
| 2.2 Increment Setpoint | Not implemented |
| 3.4 Hold, 3.5 Heat Blast, 3.2 Away codecs | Implemented; hold UX partial |
| 3.1 Schedule Settings, 3.3 Schedule Day | Not implemented |
| 5.2 Controlling sensors, 5.4 Written ODT | Implemented |
| 5.1, 5.3 | Partial / not implemented |
| 7.1 COS write, 7.2 Sync, 7.6–7.8 | Implemented |
| NACK parse | Implemented; auto-retry queue not implemented |
| 1.3 Scale; partial 1.1 | Partial |
| 1.4 Date and Time | Not implemented |
| 4.x Alerts | Parse; limited product surface |
| 8.x Identification (name attr 0x05) | Implemented |
| 6.x, 9.x, 10.x | Not implemented |

## Ports

| Source | Port |
|--------|-----:|
| Guide V1.00 | 8000 |
| Some 6000-series devices in the field | 7000 |

## Model numbers

Guide §8.1: 0=8476W, 1=8810, 2=8620W, 3=8820, 4=8910W, 5=8830, 6=8920W, 7=8840.

Also recognized in this repo: 14=8840M, 28=6003.

# Settings

FS25_AdjustSuite creates its settings file after the mod is started for the first time.

The settings file is created in the Farming Simulator 25 `modSettings` area. Use it to configure enabled adjustment ranges, prices, individual modules, and help menu display behavior.

## Adjustment Ranges

| Range | Values |
| --- | --- |
| Real | +20% to -20% in 5% steps |
| Unreal | +200% to -80% in 20% steps |
| Extreme | up to +800% in 100% steps |

By default, only **Real** is enabled.

## What Can Be Configured

- Enabled adjustment ranges
- Module availability
- Price behavior
- Help menu display
- Whether AFV, AFC, and APC respect a capacity that another mod (such as AdjustStorageCapacity) has changed at runtime, instead of overwriting it (`EXTERNALCAPACITY`, off by default) - see [Troubleshooting](Troubleshooting) for details on mod compatibility

## Recommendations

- Start with **Real** if you want balanced gameplay.
- Enable **Unreal** or **Extreme** only when you intentionally want stronger changes.
- After editing settings manually, restart the savegame and check `log.txt`.

## Deutsch

FS25_AdjustSuite erstellt die Einstellungsdatei, nachdem der Mod zum ersten Mal gestartet wurde.

Die Einstellungsdatei wird im `modSettings`-Bereich von Farming Simulator 25 angelegt. Darüber lassen sich aktivierte Wertebereiche, Preise, einzelne Module und die Anzeige im Hilfemenü konfigurieren.

### Wertebereiche

| Bereich | Werte |
| --- | --- |
| Real | +20 % bis -20 % in 5 %-Schritten |
| Unreal | +200 % bis -80 % in 20 %-Schritten |
| Extrem | bis zu +800 % in 100 %-Schritten |

Standardmäßig ist nur **Real** aktiviert.

### Was konfiguriert werden kann

- Aktivierte Wertebereiche
- Verfügbarkeit der Module
- Preisverhalten
- Anzeige im Hilfemenü
- Ob AFV, AFC und APC eine von einem anderen Mod (z. B. AdjustStorageCapacity) zur Laufzeit geänderte Kapazität respektieren, statt sie zu überschreiben (`EXTERNALCAPACITY`, standardmäßig deaktiviert) - siehe [Troubleshooting](Troubleshooting) für Details zur Mod-Kompatibilität

### Empfehlungen

- Für ein ausgewogenes Spielerlebnis mit **Real** beginnen.
- **Unreal** oder **Extrem** nur aktivieren, wenn gezielt stärkere Veränderungen gewünscht sind.
- Nach manuellen Änderungen an der Einstellungsdatei den Spielstand neu starten und `log.txt` prüfen.

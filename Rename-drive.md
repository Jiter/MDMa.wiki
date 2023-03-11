Zum Umbenennen des Laufwerknamens in `<...>L` bzw. `<...>R` (zur Links-Rechts-Erkennung) z.B. temporär eine `boot.py` mit folgendem Inhalt kopieren.

```python
new_name = "CIRCUITPYL"
import storage
storage.remount("/", readonly=False)
m = storage.getmount("/")
m.label = new_name
storage.remount("/", readonly=True)
```

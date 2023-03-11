Die Tastatur schreibt damit eine Zahl für jeden Tastendruck.

```python
from kmk.handlers.sequences import simple_key_sequence

N = len(keyboard.row_pins) * len(keyboard.col_pins) * 2

keyboard.coord_mapping = list(range(N))

layer = []

for i in range(N):
    c, r = divmod(i, 100)
    d, u = divmod(r, 10)
    layer.append(
        simple_key_sequence(
            (
                getattr(KC, 'N' + str(c)), # (X)XX
                getattr(KC, 'N' + str(d)), # X(X)X
                getattr(KC, 'N' + str(u)), # XX(X)
                KC.SPC
            )
        )
    )
keyboard.keymap = [layer]
```
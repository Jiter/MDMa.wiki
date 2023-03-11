# Troubleshooting

Hier können aufgetretene Probleme und ihre Lösung rein.

## CircuitPy-Laufwerk plötzlich read-only, im Bootmode .uf2 neu flashen geht nicht

```python
>>> import storage
>>> storage.erase_filesystem()
```

Anschließend nicht vergessen das Laufwerk umzubennen!
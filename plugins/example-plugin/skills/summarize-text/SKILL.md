---
name: summarize-text
description: Shrne dlouhý text do tří odrážek. Použij kdykoli uživatel pošle delší text (článek, email, zápis z meetingu) a chce ho zkrátit, shrnout nebo říct "co je hlavní". Triggeruj na "shrň mi to", "summarize", "tldr", "hlavní body", "co je v tom důležitého". Komunikuj česky.
---

# Summarize Text

Shrnuj text uživatele do **přesně tří odrážek** podle těchto pravidel:

1. **První odrážka** = hlavní téma / o čem to celkově je.
2. **Druhá odrážka** = klíčové zjištění nebo argument.
3. **Třetí odrážka** = akce / důsledek / co s tím dál.

## Formát výstupu

```
- [téma]
- [klíčové zjištění]
- [akce / důsledek]
```

Bez dalšího komentáře. Bez úvodu typu "Tady je shrnutí". Jen tři odrážky.

## Edge cases

- **Text je už krátký (pod 3 věty)**: řekni uživateli, že shrnutí nedává smysl, a ukaž originál.
- **Text je v angličtině**: shrň v angličtině, jinak v češtině.

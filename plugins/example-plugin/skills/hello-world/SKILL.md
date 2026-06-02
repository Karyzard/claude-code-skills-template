---
name: hello-world
description: Ukázkový skill, který demonstruje formát SKILL.md. Použij když uživatel napíše "ahoj skille", "hello world" nebo chce vidět, jak skill funguje. Komunikuj česky.
---

# Hello World

Toto je nejjednodušší možný skill. Když se aktivuje:

1. Pozdrav uživatele jménem (pokud ho znáš).
2. Řekni, že skill funguje a načítá se z `plugins/example-plugin/skills/hello-world/SKILL.md`.
3. Ukaž uživateli, jak by mohl napsat svůj vlastní skill — odkaž ho na README repa.

## Jak skilly fungují

Skill je markdown soubor s YAML frontmatter. Claude přečte `description:` a sám se rozhodne, kdy skill aktivovat. Není potřeba žádný kód.

Klíčové pravidlo: **`description:` musí jasně říct KDY skill použít a NA CO reaguje**. Špatný popis = skill se nikdy nespustí.

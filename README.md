# Skills Template

Šablona pro tvůj vlastní **Claude Code marketplace** — sbírku pluginů a skills, které si nainstaluješ do Claude Code (Desktop appka i CLI verze).

## Co je tu připravené

```
skills-template/
├── .claude-plugin/
│   └── marketplace.json          ← katalog tvých pluginů
├── plugins/
│   └── example-plugin/
│       ├── .claude-plugin/
│       │   └── plugin.json       ← manifest pluginu
│       └── skills/
│           ├── hello-world/SKILL.md
│           └── summarize-text/SKILL.md
└── README.md
```

Dvě úrovně:
- **Marketplace** (root) = repo, který obsahuje **více pluginů**.
- **Plugin** = balíček obsahující **jeden nebo více skills** (plus volitelně rules, commands, agents).

## Quick start — 5 kroků

### 1. Přejmenuj a uprav

V `.claude-plugin/marketplace.json` změň:
- `name` na něco svého (např. `tvoje-jmeno-skills`)
- `description`
- `owner.name` a `owner.email`

V `plugins/example-plugin/.claude-plugin/plugin.json` uprav `author`.

### 2. Založ GitHub repo

Musí být **veřejné** — Claude Code marketplace zatím privátní repos nepodporuje.

```bash
cd skills-template
git init
git add .
git commit -m "init marketplace"
git branch -M main
git remote add origin https://github.com/<tvuj-user>/<tvoje-jmeno-skills>.git
git push -u origin main
```

### 3. Nainstaluj v Claude Code

V Claude Code chatu (funguje v Desktop appce i CLI):

```
/plugin marketplace add <tvuj-user>/<tvoje-jmeno-skills>
/plugin install example-plugin@<tvoje-jmeno-skills>
```

> ⚠️ Po instalaci **restartuj Claude Code session** (zavři a otevři okno). `/clear` nestačí.

### 4. Vyzkoušej

Napiš do chatu:
- `ahoj skille` → měl by se aktivovat `hello-world`
- pošli článek a napiš `shrň mi to` → měl by se aktivovat `summarize-text`

Seznam nainstalovaných skills uvidíš příkazem `/plugin`.

### 5. Přidej vlastní skill

```bash
mkdir -p plugins/example-plugin/skills/muj-novy-skill
```

Vytvoř `SKILL.md`:

```markdown
---
name: muj-novy-skill
description: KDY se má skill spustit a NA CO reagovat. Tento popis je nejdůležitější — Claude podle něj rozhoduje, jestli skill aktivovat. Buď konkrétní: vyjmenuj trigger fráze, popiš situaci, řekni v jakém jazyce komunikovat.
---

# Můj nový skill

Instrukce pro Claude, co má dělat, když se skill aktivuje.
```

Pushni na GitHub, pak v Claude Code:

```
/plugin marketplace update <tvoje-jmeno-skills>
/plugin update example-plugin@<tvoje-jmeno-skills>
```

A restartuj session.

## Jak napsat dobrý skill

**Frontmatter `description:` je 90 % úspěchu.** Claude podle něj sám rozhoduje, kdy skill aktivovat — uživatel nemusí nic napsat slovo od slova.

Dobrý popis obsahuje:
1. **Co skill dělá** (jedna věta).
2. **Kdy ho použít** — vyjmenuj situace, fráze, klíčová slova.
3. **Jazyk komunikace** (pokud chceš česky, napiš to).

Špatně:
> `Skill pro shrnování textu.`

Dobře:
> `Shrne dlouhý text do tří odrážek. Použij kdykoli uživatel pošle delší text (článek, email, zápis z meetingu) a chce ho zkrátit. Triggeruj na "shrň mi to", "tldr", "hlavní body". Komunikuj česky.`

## Přidání druhého pluginu

Pluginy jsou tematické balíčky. Přidej do `plugins/` novou složku se stejnou strukturou jako `example-plugin/` a v `marketplace.json` ji zaregistruj:

```json
{
  "name": "muj-druhy-plugin",
  "description": "Popis...",
  "version": "0.1.0",
  "author": { "name": "Tvoje Jméno" },
  "source": "./plugins/muj-druhy-plugin",
  "category": "productivity"
}
```

## Troubleshooting

**`/plugin marketplace add` selhává:**
Repo musí být veřejné. Privátní repos Claude Code zatím neumí.

**`Marketplace file not found`:**
Chybí `.claude-plugin/marketplace.json` v rootu. Zkontroluj cestu.

**Plugin se nainstaloval, ale skill nereaguje:**
1. Restartuj session (zavři a otevři okno Claude Code, `/clear` nestačí).
2. Zkontroluj, že `description:` ve SKILL.md jasně říká, kdy se má aktivovat.
3. Zkus skill spustit explicitně: `použij skill <name>`.

**Aktualizace se neprojevila:**
```
/plugin marketplace update <tvoje-jmeno-skills>
/plugin update <plugin-name>@<tvoje-jmeno-skills>
```
A restartuj session.

## Užitečné odkazy

- [Claude Code dokumentace](https://docs.claude.com/en/docs/claude-code)
- Příklad reálného marketplace: [Karyzard/datawizard-skills](https://github.com/Karyzard/datawizard-skills) — 8 pluginů, 40+ skills

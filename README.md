# Formátování písňových textů a akordů

Sada pravidel a nástroj pro sjednocení zápisu písňových textů a akordů do čistého, přehledného monospaced formátu. Výstup je optimalizovaný pro tisk zpěvníků, čtení na displejích (tablety, telefony) a rychlou orientaci při hraní.

## Hlavní pravidla formátování

- **Akordy v hranatých závorkách:** Všechny akordy jsou sjednoceny do zápisu `[Akord]` na samostatném řádku přesně nad příslušnou slabikou textu (např. `[D]`, `[Hmi]`, `[F#mi]`).
- **Čistý úvod bez balastu:** Odstraňují se přebytečná metadata (např. samostatný údaj o tónině na začátku) a intro je zapsáno kompaktně na jednom řádku (`Intro: [D] [Hmi] [Hmi] [Hmi] (4x)`).
- **Číslování slok:** Číslo sloky se uvádí přímo před prvním řádkem textu (`1.  `), nikoliv na řádku s akordy.
- **Refrény a opakování:** První výskyt refrénu je označen návěštím `Ref:` na samostatném řádku. Další identická opakování se zkracují na `Ref...` (případně `Ref... (2x)`).
- **Volitelné slučování řádků (úsporný režim):**
  - *Standardní režim:* Každý verš zůstává na vlastním řádku.
  - *Kompaktní režim:* Liché a sudé řádky se spojují do jednoho delšího řádku odděleného lomítkem (` / `), což výrazně šetří místo na stránce.

---

## Ukázka výstupu

### 1. Standardní režim (bez slučování řádků)

```text
Intro: [D] [Hmi] [Hmi] [Hmi] (4x)

         [D]         [Hmi]       [D]
1.  Nejhezčí holka, tak připadla mi,
    [G]        [D]      [A]
    srkala mošt stýblem slámy.

Ref:
    [D]       [G]       [D]
    Hej hej hej hej hej,
    [D]       [G]       [D]
    hej hej hej hej hej.

2.  Já povídám jí, my byli sami:
    "Nauč mě sát stýblem slámy."

Ref...

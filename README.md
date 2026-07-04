# mod-profession-progression

Progressive primary-profession slots for AzerothCore, with Vanilla/TBC/Wrath profession locks.

## Rule

- You start with 2 primary professions.
- If your top 2 primary professions both reach 75, you earn a 3rd slot.
- If your top 2 primary professions both reach 150, you earn a 4th slot.
- Extra professions cannot pass the lower skill of the pair above them.
- When your 3rd and 4th professions both master the current era cap, you unlock 5th and 6th.
- When 5th and 6th master the current era cap, you unlock 7th and 8th, and so on.

The module only controls extra primary slots and skill caps. It does not bypass normal profession trainer tiers.

## Era math

Vanilla mode:

```ini
ProfessionProgression.ExpansionStage = 0
ProfessionProgression.VanillaSkillCap = 300
```

Active primary professions: 9

- Alchemy
- Blacksmithing
- Enchanting
- Engineering
- Herbalism
- Leatherworking
- Mining
- Skinning
- Tailoring

TBC mode:

```ini
ProfessionProgression.ExpansionStage = 1
ProfessionProgression.TbcSkillCap = 375
```

Active primary professions: 10, adding Jewelcrafting.

Wrath mode:

```ini
ProfessionProgression.ExpansionStage = 2
ProfessionProgression.WrathSkillCap = 425
```

Active primary professions: 11, adding Inscription.

## Install

Copy the folder to:

```text
Z:\ac\modules\mod-profession-progression
```

Copy/edit config:

```text
Z:\ac\modules\mod-profession-progression\conf\mod-profession-progression.conf.dist
```

Then rebuild AzerothCore.

## Notes

This zip intentionally does not include `CMakeLists.txt`.

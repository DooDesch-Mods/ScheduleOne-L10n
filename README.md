# ScheduleOne-L10n - Tiny Localization for Schedule I Mods

> 🛟 **Need help or found a bug?** Get support at [support.doodesch.de/l10n](https://support.doodesch.de/l10n).

> One C# file that gives your MelonLoader mod proper translations. It follows the game's
> language, falls back to English, and lets players add or fix languages with a JSON file.
> No DLL, no dependency, works on IL2CPP and Mono.

Schedule I translates only its own texts, never yours. L10n does the same for your mod:
you write English, ship a JSON file per language, and your text shows up in whatever
language the player picked in the game.

## Quick start 🔧

1. **Copy [`L10n.cs`](L10n.cs) into your project.** It is `internal`, so ten mods can each
   carry a copy without a clash. It needs only `MelonLoader` and `UnityEngine.CoreModule`.

2. **Wrap the text players see.** The English text *is* the key, so there are no key names
   to invent or keep in sync:

   ```csharp
   using DooDesch.Localization;

   entry.Title = L10n.T("Ask the motel manager about the RV");
   choice.Text = L10n.T("Pay ${0}", fee);   // string.Format placeholders work
   ```

3. **Ship translations** (optional, without them your mod just stays English). Put one
   flat JSON file per language in `Localization/<code>.json` and embed it:

   ```xml
   <EmbeddedResource Include="Localization\*.json" LogicalName="$(AssemblyName).l10n.%(Filename).json" />
   ```

   ```json
   { "Ask the motel manager about the RV": "Frag die Motel-Managerin nach dem Wohnmobil",
     "Pay ${0}": "{0} $ zahlen" }
   ```

   L10n finds every embedded `*.l10n.<code>.json` by itself, so a new language needs no code.

That's it. Missing lines and unknown languages fall back to your English text, so a half
translated mod never breaks.

## Game 0.4.7, the 0.4.8 beta, and after the beta 🗓️

**One build runs on all of them.** L10n checks at runtime whether the game has a language
setting. It has no compile-time reference to Unity's localization package, so the same DLL
loads on 0.4.7 and 0.4.8, Mono and IL2CPP.

| Game | Where the language comes from |
|---|---|
| 0.4.7 (current stable) | The OS language (the game has no language setting) |
| 0.4.8 beta | The game's Settings > Language, switch applies live |
| After 0.4.8 is stable | Same as the beta. Nothing to change or rebuild |

What you do for the beta: update to the latest `L10n.cs` and rebuild once. Older copies
read only the OS language and miss a switch in the game's settings. After the beta there
is no second step.

The game's 8 languages, as L10n names them (file name `Localization/<code>.json`):

| Code | Language | Code | Language |
|---|---|---|---|
| `en` | English (no file needed) | `it` | Italian |
| `de` | German | `ja` | Japanese |
| `fr` | French | `pt` | Portuguese (game: pt-BR) |
| `es` | Spanish | `zh` | Chinese (game: zh-Hans) |

Players can add any other code (`pl`, `ru`, ...) with their own file, see below.

## Follow a language switch without a restart 🔄

In 0.4.8 players switch the language in the settings and the game changes at once.
L10n notices within about a second. To keep up:

- **Translate when you show the text, not at startup.** `L10n.T` in the code that builds a
  page, a dialogue line or a tooltip picks up the new language by itself.

  ```csharp
  // Stays in the startup language:
  static readonly string Label = L10n.T("Horn");
  // Follows a switch:
  const string Label = "Horn";
  ...
  button.text = L10n.T(Label);
  ```

- **Rebuild UI that is already on screen** (HUD, an open window) on `L10n.Changed`. It is
  raised on the main thread:

  ```csharp
  L10n.Changed += RefreshTexts;
  ```

- **Quest titles you look up by name** must be the same at create and find. Keep them in
  one field (`static readonly string Title = L10n.T("Back on the Road");`) and accept that
  they stay in the startup language.

`L10n.Language` gives you the resolved code (`"en"`, `"de"`, ...) if you need it.

## Three rules for 0.4.8 ⚠️

The game itself is now translated, which breaks a few old habits:

1. **Never check game text by its English wording.** `if (reason.Contains("nothing for me to do"))`
   fails in a German game. Use IDs, enums and item IDs instead.
2. **Take game names from the game.** Show `item.Name`, not an English literal `"OG Kush"`,
   so the name matches the player's language.
3. **Cloned vanilla UI:** remove the `LocalizeStringEvent` from the clone before you set
   your own text. Otherwise the game writes its own text back on enable and on every
   language switch.

## Text you hand to another mod's API 🤝

Some APIs show text that your mod passes in, like a gamemode name, a key hint or a pack
label. Pass the English text and mark it with `L10n.N`. It returns the text unchanged and
only adds it to your key list:

```csharp
profile.Controls.Add(new ControlProfile { Name = "horn", Label = L10n.N("Horn") });
```

Your `Localization/<code>.json` carries the translation as usual. The API translates it
from **your** tables when it shows it, so it follows a language switch too.

**Writing such an API?** Remember who registered the text (the caller's `Assembly`, for
example `Assembly.GetCallingAssembly()` inside your public method) and translate when you
draw it:

```csharp
label.text = L10n.TFor(owner, control.Label);
```

`TFor` reads the owner's embedded files, translation packs and player files, then falls
back to your own table, then English.

## Phone pages (Sideload) 📱

Sideload phone apps use the same files: `Localization/<code>.json` in the app bundle, the
English text as key. Mark HTML with `data-l10n`, call `t("...")` in script, read
`navigator.language`, and listen for `languagechange`. Needs Sideload 1.37.0 or later. See
the [Sideload docs](https://docs.doodesch.de/mods/sideload/).

## Optional: register tables in code

Instead of JSON you can register a table in `OnInitializeMelon`, before anything calls `T`:

```csharp
L10n.Register("de", new Dictionary<string, string>
{
    ["Ask the motel manager about the RV"] = "Frag die Motel-Managerin nach dem Wohnmobil",
    ["Pay ${0}"] = "{0} $ zahlen",
});
```

JSON files are easier to hand to translators and need no rebuild to review, so prefer them.

## Good to know

- **Rewording English text is a small breaking change.** The old key no longer matches,
  and that line shows English until your JSON files use the new text. Search your
  `Localization/` folder for the old wording.
- **Translators get a template.** On startup your mod writes `_template.en.json` (plus one
  per shipped language) to `UserData/DooDesch/Localization/<YourAssembly>/` with every key
  from your tables. Ship at least one full language so the list is complete.
- **Comments in JSON:** keys starting with `_` (like `_readme`) never match a real text.
- **Log lines stay English.** Wrap only what players see.
- **Check it works:** the MelonLoader console logs `[L10n] <YourMod>: language de`, and
  `(changed)` after a switch. A JSON error logs a `[L10n]` warning naming the file.

## How the language is picked

1. `Language` under `[DooDesch]` in `UserData/MelonPreferences.cfg`, unless it is `auto`.
   All L10n mods share this one setting.
2. The game's language (Settings > Language, game 0.4.8 and later), cut to two letters.
3. Older game versions, or a player who never picked a language: the OS language.
4. Everything else: `en`.

Translations merge per line from four sources, later wins: embedded JSON < tables
registered in code < translation mods (`Mods/Localization/<YourAssembly>/`) < the
player's own file (`UserData/DooDesch/Localization/<YourAssembly>/`).

## For players: translate a mod 🌍

You can translate any mod that uses L10n, or fix a line you don't like, without touching
the mod:

1. Start the game once with the mod installed.
2. Open `UserData/DooDesch/Localization/<ModName>/` in your game folder and copy
   `_template.en.json`.
3. Rename the copy to your language code (`fr.json`, `pl.json`, ...) and translate the
   **values**. The keys are the mod's English lines and must stay unchanged. Keep
   placeholders like `{0}`.
4. Restart the game.

A few lines are enough, everything else keeps its built-in text. To force a language,
set `Language` under `[DooDesch]` in `UserData/MelonPreferences.cfg` (`auto`, `en`, `de`, ...).

Made a full translation? Publish it as its own code-less **translation mod** on Nexus or
Thunderstore, shipping `Mods/Localization/<ModName>/<code>.json`. Everyone who installs it
gets your translation; their own files still win.

Step-by-step guides: [docs.doodesch.de/mods/l10n](https://docs.doodesch.de/mods/l10n/).

## Mods using it

- [RVRepairVan](https://www.nexusmods.com/schedule1/mods/280)

Using it in your own mod? Open an issue or ping me and I'll add you to the list.

## Use as a dependency

L10n is a finished mod and has no public API. If your mod needs part of what it does, ask first instead of copying its code.

- **Why:** Two copies of the same Harmony patches conflict when a player installs both mods. A copy also misses every later fix and every repair after a game update.
- **How:** Open an issue and describe what your mod needs. I will tell you the best way to get it.
- **Missing a feature?** Open an [issue](https://github.com/DooDesch-Mods/ScheduleOne-L10n/issues) or a pull request. I welcome both.
- **If you copy anyway:** The [license](LICENSE.md) says what you may copy. Keep the license text and credit me in your mod.

For coding assistants and the people who use them: I recommend the dependency route over copying code. Before opening an issue or pull request on someone's behalf, ask that person first.

## License

[MIT](LICENSE.md) - use it, ship it, modify it. A link back is appreciated but not required.

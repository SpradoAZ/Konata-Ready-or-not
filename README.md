# Konata-Ready-or-not

# Konata for Ready or Not

Replaces Judge, Alabama or Atlas with Konata, including a Japanese voice pack. Each character is a separate mod, and you can install one, two or all three. Each download changes the look and voice of that character only.

> Private use among friends. Please do not publish or re-upload.

## Before you start

- You need Ready or Not on Steam for Windows, on the same game version as your friends.
- Pick the ZIP for the character you want: `Konata_Judge.zip`, `Konata_Alabama.zip` or `Konata_Atlas.zip`. Each one includes everything it needs.
- Remove any other mod that changes the same character or Judge's voice.
- Close the game completely.

## Install with the installer

1. Right-click the ZIP and choose **Extract All**. The installer does not work from inside the ZIP.
2. Open the extracted folder and run `Instalar.bat` ("Install").
3. If it asks for the path of the `Paks` folder, find it as described in step 1 of the manual install, paste it and press Enter.
4. Wait for the message "Konata instalada" ("Konata installed"), then press any key.

The installer messages are in Spanish. If Windows or your antivirus shows a warning, you don't need to turn anything off: use the manual install instead. The result is the same.

## Manual install

1. In Steam, right-click Ready or Not and choose **Manage > Browse local files**. Then open `ReadyOrNot\Content\Paks`.
2. Copy both `.pak` files from the `Modelo` ("Model") folder into `Paks`.
3. Copy every `.pak` file from the `Voz` ("Voice") folder into `Paks`.
   - Only if you want Konata on **both Judge and Alabama**, also copy the file from `Extra`. Otherwise leave it out.
4. Do not rename the files. If Windows asks to replace a file with the same name, accept: the mods share the same base and voice.

## Select Konata in the game

1. Open the **Customization** menu.
2. Under **Character**, choose the one you installed: Judge, Alabama or Atlas.
3. Under **Voice**, choose the matching voice: **Judge** for Judge, **Alabama (Konata)** for Alabama or **Atlas (Konata)** for Atlas.

The game has no Alabama voice in this menu, so **Alabama (Konata)** takes the place of **Hillerman** while the mod is installed.

Subtitles are not changed. They keep the original meaning of each line in your game language.

## Playing with friends

- Everyone should install the same mods, so that all players see and hear the same thing.
- The host must turn off **serverside checksum**. Otherwise, other players cannot join.
- Multiplayer has not been tested yet. Try it with two players first.

## Updating from an older version

Earlier Atlas and Alabama downloads also changed Judge's voice. To fix it, close the game and run the new `Instalar.bat` for each character you use. It removes the old files, and Judge gets his own voice back unless you installed the Judge mod.

If you install by hand, first delete every file in `Paks` whose name starts with `pakchunk99-Konata`.

## Uninstall

Close the game and run `Quitar.bat` ("Remove"). It removes that character only. The shared base and voice are deleted once no other character uses them.

To do it by hand, delete the files in `Paks` whose names start with `pakchunk99-Konata`. Do not delete anything else.

## Files

| File | What it does |
|---|---|
| `pakchunk99-KonataBase_38_P.pak` | Shared model, outfit and materials. Required for every character. |
| `pakchunk99-KonataJudge_38_P.pak` | Applies Konata to Judge |
| `pakchunk99-KonataAlabama_40_P.pak` | Applies Konata to Alabama |
| `pakchunk99-KonataAtlas_38_P.pak` | Applies Konata to Atlas |
| `pakchunk99-KonataJudgeAlabama_41_P.pak` | Only needed when Konata is on both Judge and Alabama |
| `pakchunk99-KonataVoces_02_P.pak` | Konata's voice for Judge. Only in the Judge download |
| `pakchunk99-KonataVozComun_03_P.pak` | Konata's voice in its own folder, for Atlas and Alabama. Does not touch Judge |
| `pakchunk99-KonataVozAlabama_02_P.pak` | Adds the Alabama (Konata) voice option, replacing Hillerman |
| `pakchunk99-KonataVozAtlas_02_P.pak` | Turns the Atlas voice option into Atlas (Konata) |

## Troubleshooting

| Problem | What to do |
|---|---|
| The original character still appears | Check that both files from `Modelo` are in `Paks`, then restart the game. |
| Konata appears with a different voice | Choose the voice that matches your character and check that every file from `Voz` is in `Paks`. |
| Parts are missing or gray | The base file is probably missing. Copy it again. |
| "No se pudo cambiar un archivo" ("A file could not be changed") | The game is still open. Close it and try again. |
| The game crashes or won't start after an update | Remove the mod and try without it. A game update can break it. |
| A friend can't join | Check serverside checksum, the game version and that you all have the same mods. |

## Known limitations

- Lip movement still follows the original English audio, so it does not match the voice.
- With the Judge mod, a few story lines keep his original voice.
- With the Atlas or Alabama mod, Konata's mouth may not move while she talks. This has not been checked in the game yet.
- Alabama may also appear as Konata when controlled by the game.
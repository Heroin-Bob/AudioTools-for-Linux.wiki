The below table details plugins that have been tested and the conditions for those tests. If any extra software or setting is needed aside from what is included in the requirements section of the readme it will be noted in the Notes column. Otherwise, assume you need everything in the requirements for each plugin to function.

Definitions:<br>
✅ - Fully Compatible<br>
⚠️ - Somewhat Compatible<br>
❌ - Incompatible<br>
"No UI Mode" - In Reaper you can remove a plugins UI and control the values in the plugin using Reaper's built-in UI. See <a href="https://github.com/user-attachments/assets/08e315f9-9d1f-4552-a980-df75ba0605c2">this image</a> for a screenshot of what this button looks like.

<details>
<summary><b>Sought after compatibilty...</b></summary>
Below is a list of plugins that are popular but information on their compatibility is needed. If you have experience with any of these or any other unlisted plugins, please reach out with the following information (remember, incompatibility is just as useful info as full/minor compatibility):<br>
<i>What distro did you use? What DAW did you use? What version of WINE did you use? Was there any additional setup needed and how did you obtain it? How compatible is it? If there are graphical issues can they be bypassed using No UI mode in Reaper?</i><br><br>
- JST Howard Benson Vocals<br>
- Melodyne<br>
- Kontakt + Kontakt Libraries

</details>
<br>

| Plugin  | Compatibility | Free/Paid | Tested Distros | Tested WINE versions | Notes
| ------------- | ------------- |---|---|---|---|
| <a href="https://joeysturgistones.com/products/toneforge-menace">JST Toneforge Menace</a> | ✅ | Paid | Ubuntu/Pop OS | 6.0/9.0 | |
| <a href="https://www.overloud.com/products/voice">Overloud Gem Voice</a> | ✅ | Paid | Ubuntu/Pop OS | 6.0/9.0 | |
| <a href="https://www.waves.com/plugins/clarity-vx">Waves Clarity Vx/Vx Pro</a> | ⚠️ | Paid | Pop OS | 6.0 | Plugin will load and function, but can encounter a graphical error that will crash the plugin. This can be avoided in No UI mode with no loss in functionality |
| <a href="https://www.neuralampmodeler.com/">Neural Amp Modeler</a> | ✅ | Free | Ubuntu/Pop OS | 6.0 | |
| <a href="https://www.antarestech.com/products/auto-tune/artist">Antares AutoTune Artist</a> | ⚠️ | Paid | Pop OS | 6.0 | UI is very slow and buggy to respond. Can sometimes cause your session to crash and prevent your session from opening again (can be saved by editing the session file in a text editor and removing the plugin from the session). Can be used in No UI Mode to avoid these issues. |
| <a href="https://theperfectdrums.com/">Naughty Seal Perfect Drums</a> | ✅ | N/A | Pop OS | 6.0 | Perfect Drums 2 was released and replaced PD 1. Then it was turned into <a href="https://www.dwdrums.com/software/">https://www.dwdrums.com/software/</a>. PD 1 may be forever unavailable for purchase as Naughty Seal no longer exists. |
| <a href="https://valhalladsp.com/shop/reverb/valhalla-vintage-verb/">Valhalla VintageVerb</a> | ✅ | Paid | Pop OS | 6.0 | |
| <a href="https://oeksound.com/plugins/soothe2/">Oeksound Soothe2</a> | ✅ | Paid | Pop OS | 6.0 | |
| xfer Records Serum | ❌ | Paid | Pop OS | 6.0 | Graphics do not load properly or the plugin will fail to load at all, crashing the DAW |
| <a href="https://line6.com/helix/helixnative.html">Line 6 Helix Native</a> | ✅ | Paid | Ubuntu/Pop OS | 6.0/9.0 | May get a minor error as it relates to NTLM support in winbind. This can be resolved by running `sudo apt install --reinstall winbind` |


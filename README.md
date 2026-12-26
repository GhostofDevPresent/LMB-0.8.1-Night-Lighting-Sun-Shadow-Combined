# LMB-0.8.1-Night-Lighting-Sun-Shadow-Combined

**An unofficial community combination of CRSN's Night Lighting Fix and Peacerabbit's Sun Shadow Fix for LARP More Better (LMB) v0.8.1.**

This project combines improved nighttime building illumination with sharper sun shadows, bringing both modifications together in one build.

**Features**

CRSN Night Lighting Fix

Improved nighttime lighting around buildings.

Better-looking illuminated buildings and environmental lights.

Night Lighting launcher support.

Peacerabbit Sun Shadow Fix

Sharper cascaded sun shadows.

Additional sun-shadow configuration options.

Local shadow controls.

RR firefly clamp to help reduce unwanted reflection artefacts.

**Combined Build**

Both modifications are integrated into the same LMB v0.8.1 source tree.

The combined build uses the Night Lighting launcher (Play Night Lighting.cmd) while retaining the Sun Shadow Fix features.

*Requirements*

LARP More Better v0.8.1.

Compatible game files.

Windows PC.

Follow the original modifications' compatibility requirements.

**Installation**

Important: The following installation sequence is recommended based on my own testing. In particular, reinstalling the original Sun Shadow Fix after installing the combined Night Lighting build was necessary to get both modifications working correctly on my setup.

Install LARP More Better v0.8.1 as normal.

Install the combined Night Lighting + Sun Shadow build from this repository by exctracting the content of the .zip next to your launcher file. Combine contents of /bin folder.

After installing the combined build, reinstall Peacerabbit's original Sun Shadow Fix using its original installation instructions.

Launch the game using Play Night Lighting.cmd.

Check the F10 Graphics menu for the Sun Shadow Fix settings.

Why reinstall the Shadow Fix?

During my testing, the combined build displayed the Sun Shadow Fix menu, but the shadow improvements did not initially appear to work correctly. Reinstalling the original Sun Shadow Fix afterwards resolved this on my setup, and both modifications then appeared to work together.

Your results may vary depending on your game installation and configuration.

**In-game settings**

The Sun Shadow Fix options are available through the F10 Graphics menu.

Depending on the installed configuration, these include:

RR Firefly Clamp.

Local Shadow Bubble.

Sun Cascade Lambda.

Sun Shadow Distance.

Some settings may have a more noticeable visual effect than others.

**Building from source**

The repository includes the combined source code and Night Lighting build scripts.

Build requirements include:

Rust toolchain 1.98.1.

Visual Studio C++ Build Tools with the x64 MSVC toolchain.

DirectX Shader Compiler (DXC).

Git.

Windows SDK.

Refer to the included build instructions for the exact build command and setup.

**Credits**

Full credit goes to the original developers:

CRSN – Night Lighting Fix.

Peacerabbit – Sun Shadow Fix.

LARP More Better team – Original LMB project.

This project would not exist without their original work.

Additional assistance with combining the source code and build troubleshooting was provided by ChatGPT (OpenAI).

**Licence**

This project incorporates modifications released under the GNU General Public License v3.0 (GPL-3.0).

Please refer to the included licence files and original projects for copyright notices and licensing information.

**Disclaimer**

This is an unofficial community modification.

It is not affiliated with, endorsed by, or supported by the LARP More Better developers or the original modification authors.

Always back up your original game installation before installing modifications.

Use at your own risk.

**Feedback**

If you encounter problems, please report them through the GitHub Issues page, including your game version, installation details and any relevant logs.

Enjoy sharper shadows and better-looking nights!

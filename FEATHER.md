# Feather injection

Inject these **five** files into the same Telegram IPA. Use the files produced by the GitHub Action, not the originals:

1. `CydiaSubstrate.dylib`
2. `MultiTele.dylib`
3. `Mx.dylib`
4. `iQTele.dylib`
5. `Lead.dylib`

`CydiaSubstrate.dylib` is the ElleKit/Substrate compatibility runtime required by iQTele. The build patches iQTele to load it from `@executable_path/CydiaSubstrate.dylib`, so a separate `.framework` folder is not required.

Recommended: add `CydiaSubstrate.dylib` first in Feather, then the other four.

Do not inject the original iQTele dylib together with the managed build output.

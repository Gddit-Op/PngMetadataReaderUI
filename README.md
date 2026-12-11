# PngMetadataReaderUI
Png Files read metadata with UI Avalonia .NET core

Neben einzelnen Bildern kann über **Eingabeordner extrahieren...** ein Ordner
ausgewählt werden. Alle unterstützten Bilder (PNG, JPG, JPEG und WebP) direkt in
diesem Ordner werden verarbeitet; die erzeugten TXT- und Workflow-JSON-Dateien
werden neben den jeweiligen Bildern gespeichert. Unterordner werden nicht
durchsucht.

Bei ComfyUI-Bildern werden verbundene `CLIPTextEncode`-Nodes als positive und
negative Prompts ausgewertet. Wenn mindestens ein nicht leerer Prompt vorhanden
ist, wird zusaetzlich `<Bildname>_prompts.txt` neben dem Bild gespeichert.
Bei der Ordneranalyse werden stattdessen die Prompts aller Bilder im Format
`positive:...` / `negative:...` gesammelt in `prompts.txt` geschrieben.

## NativeAOT publish

Install the .NET 11 SDK and the Visual Studio **Desktop development with C++**
workload. On Windows, the repository script lets Native AOT initialize the
Visual C++ toolchain even when the shell was started by another Visual Studio
version.

```powershell
.\scripts\publish-aot.ps1
```

The optimized .NET 11 publish uses Native AOT and favors executable size.
The self-contained Windows x64 output is written to
`PngMetadataReaderUI\bin\Release\net11.0\win-x64\publish`.

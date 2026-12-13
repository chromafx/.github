<p align="center">
  <img src="https://raw.githubusercontent.com/chromafx/chromafx/master/assets/banner.png" alt="ChromaFx" width="720" />
</p>

<h1 align="center">ChromaFx</h1>

<p align="center">
  <strong>Modern .NET image processing — pure managed C#, no native codec DLLs.</strong>
</p>

<p align="center">
  <a href="https://chromafx.net">chromafx.net</a> ·
  <a href="https://www.nuget.org/packages/ChromaFx/">NuGet</a> ·
  <a href="https://github.com/chromafx/chromafx">Library</a> ·
  <a href="https://github.com/chromafx/chromalab">ChromaLab</a> ·
  <a href="https://github.com/chromafx/chromafx-site">Docs</a>
</p>

---

### What we build

| Repo | What it is |
|------|------------|
| **[chromafx](https://github.com/chromafx/chromafx)** | Library — managed codecs + filters on .NET 10; opt-in PixelArt, Retro, and Native (WebP/AVIF/JPEG XL, still + animated) |
| **[chromalab](https://github.com/chromafx/chromalab)** | Desktop image editor (Avalonia) — layers, filters, macros/bulk, ORA, anim preview, Lucide toolbar; [releases](https://github.com/chromafx/chromalab/releases) (`v0.6.1`) |
| **[chromafx-site](https://github.com/chromafx/chromafx-site)** | Docs for [chromafx.net](https://chromafx.net) (Cloudflare Pages) |
| **[.github](https://github.com/chromafx/.github)** | Organization profile README |

### Why ChromaFx

- **Deploy anywhere** — fully managed codecs; nothing extra for Docker/Lambda multi-arch
- **Explicit API** — `Mutate` / `Clone`, typed encoders, public `ImageFormats` registry
- **Lean stack** — no third-party NuGet dependencies on the hot path
- **Pixel art (opt-in)** — Scale2x / Scale3x / Hq2x–4x / CleanEdge / Eagle / SaI and `RotateSprite` / `CleanEdgeRotate` via `ChromaFx.PixelArt`
- **Retro (opt-in)** — palettes + Millennium / classic FX / plasma / fire / Scanlines / Crt via `ChromaFx.Retro`
- **Native codecs (opt-in)** — WebP, AVIF, and JPEG XL via `ChromaFx.Native` (still + animated); the meta-package stays free of native binaries

NuGet **0.8.1** — package layout and SemVer: [packages](https://chromafx.net/guide/packages).

```bash
dotnet add package ChromaFx
dotnet add package ChromaFx.PixelArt   # optional
dotnet add package ChromaFx.Retro      # optional
dotnet add package ChromaFx.Native     # optional
```

```csharp
Image.Load("input.png")
    .Mutate(ctx => ctx.Resize(800, 600).Brightness(0.1f))
    .Save("output.jpg", new JpegEncoder { Quality = 85 });
```

### Links

- Site: [chromafx.net](https://chromafx.net)
- Site source: [chromafx/chromafx-site](https://github.com/chromafx/chromafx-site)
- Desktop lab: [chromafx/chromalab](https://github.com/chromafx/chromalab) ([releases](https://github.com/chromafx/chromalab/releases))
- Packages: [ChromaFx](https://www.nuget.org/packages/ChromaFx/) · [ChromaFx.PixelArt](https://www.nuget.org/packages/ChromaFx.PixelArt/) · [ChromaFx.Retro](https://www.nuget.org/packages/ChromaFx.Retro/) · [ChromaFx.Native](https://www.nuget.org/packages/ChromaFx.Native/)
- License: Apache 2.0

Fork of [Structure.Sketching](https://github.com/JaCraig/Structure.Sketching) by JaCraig. Maintained by Ho Tzin Mein.

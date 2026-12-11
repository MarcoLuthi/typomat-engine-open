# Typomat Engine for Apple platforms

Typomat Engine makes real fonts from a handful of numbers. Pick a family, such as a sans, a Didone, a slab or a script, and set its dials: weight, contrast, width, serifs, slant and more. The engine draws every letter to match and compiles a font you can install, ship or use straight away. It runs on the device, in a fraction of a second, with no network and no dependencies.

It isn't AI. Every letter is drawn by hand-written code that follows the dials, so the same numbers always give the same font, byte for byte, on every device. It's the engine inside the [Typomat](https://www.typomat.app) app.

## What you can build with it

- **A font maker in your app.** Your users turn a dial and watch the letters redraw as they move it, then save a real font.
- **A font for every customer.** Brand kits, greeting cards, games, signage: give each customer or project a typeface of its own, made from a few numbers you store with it.
- **Type that fits the job.** A whole family of weights from one recipe, or a small font of only the characters a screen needs.
- **Letter previews and editors.** Draw any letter as a `CGPath` for your own views, without compiling a font at all.

## What's inside

- **17 families**, each drawing every letter its own way: sans, display sans, book serif, Didone, Clarendon, slab, monospace, typewriter, italic, chancery, calligraphic, blackletter, script, octagon, Art Deco, Italienne and pixel.
- **36 named starting points**, from Standard, Grotesk and Old Style to Fat Face, Stencil, Brush, Drop Shade and Dot Matrix, grouped as Sans, Serif, Mono, Italic, Pen, Script, Hand, Display and Pixel.
- **120 parameters** across the families, each with its own range and default.
- **271 characters**: the Latin alphabet with the accents of most European languages, figures, punctuation and common symbols, kerned.
- **TTF, OTF, WOFF and WOFF2** output.
- iOS 17, macOS 14 and Mac Catalyst 17 or later. A signed binary Swift package with no network use.

## Install

In Xcode, add the package at `https://github.com/MarcoLuthi/typomat-engine-open`, or in `Package.swift`:

```swift
.package(url: "https://github.com/MarcoLuthi/typomat-engine-open", from: "2.0.0")
```

It needs no account or token. Your licence key, in your code, decides what the engine does.

A licence that has ended goes on covering the versions that came out while it ran. `Package.resolved` pins one for good, so those builds go on working.

## Make your first font

```swift
import SwiftUI
import TypomatEngine

let engine = TypomatEngine(licenseKey: "TM2...")

var recipe = Recipe(name: "Acme Sans", parameters: ["weight": 118, "contrast": 0.3])
recipe.metadata.designer = "Acme"

// Compiling happens off the main thread.
let data = try await engine.compile(recipe)
try data.write(to: fileURL)

// Or use it in this app straight away.
let font = try await TypomatEngine.registerFont(data)
Text("Hello").font(.custom(font.postScriptName, size: 32))
```

A recipe is `Codable`. Store it instead of the font: it's about a kilobyte, it compiles to the same bytes every time, and later engines read it again.

```swift
let stored = try JSONEncoder().encode(recipe)
let again = try JSONDecoder().decode(Recipe.self, from: stored)
```

## Families and starting points

A font is drawn in one family: one way of drawing every letter, such as `"sans"`, `"didone"`, `"blackletter"` or `"pixel"`. A recipe that names none is `"sans"`.

```swift
let display = Recipe(name: "Acme Didone", family: "didone", parameters: ["weight": 118, "contrast": 0.92])
```

Each family has its own parameters, with its own ranges and defaults, and only those apply: a parameter the family doesn't have throws a `TypomatError` with code `.unknownParameter`. A sans font also has a `design`: `"grotesque"` (the default), `"geometric"` or `"humanist"`.

`Catalog.families` lists each family with its parameters (`dials`) and its named starting points (`starts`). `family.recipe(start)` makes a start into a recipe you can then adjust:

```swift
let catalog = try engine.catalog()
let didone = catalog.families.first { $0.id == "didone" }!
var recipe = didone.recipe(didone.starts[0])   // the Didone start
recipe.parameters["weight"] = 130
```

`catalog.familyGroups` files the starts in the order a picker shows them: Sans, Serif, Mono, Italic, Pen, Script, Hand, Display and Pixel.

## Smaller fonts and other formats

```swift
try await engine.compile(recipe, format: .woff2)
try await engine.compile(recipe, characters: "0123456789")
try await engine.compile(recipe, characters: .sets("lowercase", "digits"))
try await engine.compile(recipe, characters: .ranges(0x41...0x5A))
try engine.coverage("Hello!", recipe: recipe)          // what a font would hold
```

## Drawing without compiling

```swift
let path = try engine.outline("a", recipe: recipe).path    // a CGPath, y up
let run = try engine.glyphs("Hello", recipe: recipe)       // a CGPath per glyph, y down, with advances and kerning
```

These are synchronous and safe on any thread. A dial can call them on every change.

## What else it has

`engine.catalog()` lists every parameter with its widest range, every character, and the families with their parameters and starting points. `engine.metrics(recipe)` gives a font's ascender, descender, cap height and line spacing, in font units. `engine.family(recipe)` gives the weights a recipe makes, its own and those in `recipe.weights`: a font family in the menu's sense, not the recipe's `family`. Everything that can fail throws a `TypomatError`, with a `code` to branch on and a `message` for your logs.

## Trying it without a licence

`TypomatEngine()` works in evaluation mode, under the evaluation terms in the [Engine License](https://engine.typomat.app/license#evaluation). It draws and compiles A to Z and a to z only: any other character comes back with `isMissing` and `isWithheld` set, and compiled fonts say what they are in their names and terms. `engine.license` tells you which mode you're in and why. The licence key is checked offline, and nothing leaves the device.

Most plans work only in the apps your key names. Add your app's bundle ID in [your account](https://engine.typomat.app/account), and copy the new key it gives you. In any other app, `engine.license.reason` is `.app`, and the engine runs in evaluation mode.

## Things to know

- It's a dynamic framework, which an app embeds by itself. A command-line tool has nowhere to embed it, so ship the framework beside the tool and link with `-rpath @loader_path`.
- `registerFont` lasts until the app quits or you call `unregister()`.
- Registering a font under a name you've already registered replaces it. A SwiftUI view may keep showing the earlier one until it asks for the font again, so give each look its own recipe `name` if a view must change at once.
- If your app has its own type called `Recipe`, reach this one as `TypomatEngine::Recipe`. That takes Swift 6.3 or later.

## Learn more

- [Apple quickstart](https://engine.typomat.app/docs/quickstart/apple): a font on screen in a few minutes.
- [Swift SDK reference](https://engine.typomat.app/docs/sdk/swift): every method, type and error code, and what happens to recipes from older engines.
- [Font controls on Apple platforms](https://engine.typomat.app/docs/font-controls/apple): dials that redraw letters as they turn.
- [Parameters](https://engine.typomat.app/docs/parameters): what each dial does.
- [Pricing and licences](https://engine.typomat.app/pricing).

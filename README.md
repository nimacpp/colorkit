# ColorKit

**A lightweight ANSI color and text styling library for Lucy.**

ColorKit makes terminal output more expressive with an extensive collection of foreground colors, background colors, text styles, and dynamic color support.

It provides a simple, chainable API through Lucy's `String` class, allowing you to style strings directly without manually writing ANSI escape sequences.

## Features

- Standard foreground colors
- Bright foreground colors
- Standard and bright background colors
- Extended 256-color palette
- TrueColor (24-bit RGB) support
- Text formatting and styling
- Semantic styles for success, error, warning, info, and debug messages
- Dynamic foreground and background colors
- Simple, chainable string methods

## Installation

Download `colorkit.lucy` and place it in your project's library directory.

Import it into your Lucy application using the appropriate local module import mechanism.

## Usage

### Basic Colors

```lucy
println "Hello, World!".red()
println "Success!".green()
println "Warning!".yellow()
println "Information".cyan()
```

### Background Colors

```lucy
println "Important".bg_red()
println "Highlighted".bg_blue()
println "Terminal Output".bg_green()
```

### Text Styles

```lucy
println "Bold Text".bold()
println "Italic Text".italic()
println "Underlined Text".underline()
println "Strikethrough".strikethrough()
```

### Extended Colors

```lucy
println "Orange".orange()
println "Purple".purple()
println "Turquoise".turquoise()
println "Coral".coral()
```

### TrueColor (RGB)

ColorKit supports dynamic 24-bit RGB colors.

```lucy
println "Custom Color".rgb(255, 120, 80)
println "Custom Background".bg_rgb(30, 40, 50)
```

### 256-Color Mode

```lucy
println "Custom ANSI Color".ansi256(208)
println "Custom ANSI Background".bg_ansi256(24)
```

### Semantic Styles

```lucy
println "Operation completed".success()
println "Something went wrong".error()
println "Be careful".warning()
println "Application started".info()
println "Debug information".debug()
```

## Requirements

- Lucy runtime
- A terminal that supports ANSI escape sequences

Some styling features may depend on terminal capabilities.

## Compatibility

ColorKit is designed for Lucy applications running in ANSI-compatible terminals.

## License

See the repository's `LICENSE` file for licensing information.

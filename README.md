# ALTO Language Detector

ALTO Language Detector identifies the programming language of a code snippet
and returns it with a confidence score between 0 and 1. It scores each snippet
against language profiles written as plain PHP arrays, and confirms PHP code
with the PHP tokenizer.

<p align="center">
  <a href="https://github.com/altophp/language-detector"><img alt="PHP Version" src="https://img.shields.io/badge/PHP-8.3+-1e40af?logoColor=white&amp;labelColor=000"></a>
  <a href="https://github.com/altophp/language-detector/actions"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/altophp/language-detector/CI.yml?branch=main&amp;label=Tests&amp;logoColor=white&amp;logoSize=auto&amp;labelColor=000&amp;color=2563eb"></a>
  <a href="https://packagist.org/packages/alto/language-detector"><img alt="Packagist Version" src="https://img.shields.io/packagist/v/alto/language-detector?label=Stable&amp;logoColor=white&amp;logoSize=auto&amp;labelColor=000&amp;color=4ba3f7"></a>
  <a href="https://github.com/sponsors/smnandre"><img alt="GitHub Sponsors" src="https://img.shields.io/github/sponsors/smnandre?logo=github-sponsors&amp;logoColor=4ba3f7&amp;logoSize=auto&amp;label=%20Sponsor&amp;labelColor=000&amp;color=2979ff"></a>
  <a href="./LICENSE"><img alt="License" src="https://img.shields.io/github/license/altophp/language-detector?label=License&amp;logoColor=white&amp;logoSize=auto&amp;labelColor=000&amp;color=1e40af"></a>
</p>

Use it to pick a syntax highlighter, label a pasted snippet, or route code to
the right tool when the language is not declared. The package has no runtime
dependencies, ships profiles for 12 languages, and accepts your own profiles
for any other language.

```php
$detector->detect('package main')->getLanguage(); // "go"
```

## Installation

Install ALTO Language Detector with Composer:

```bash
composer require alto/language-detector
```

ALTO Language Detector requires PHP 8.3 or later.

The `tokenizer` extension, enabled in standard PHP builds, confirms PHP code.
Without it, PHP is scored like the other languages.

## Quick Start

Create a detector from the bundled profile directory, then pass it a snippet:

```php
use Alto\LanguageDetector\LanguageDetector;

$detector = new LanguageDetector(__DIR__.'/vendor/alto/language-detector/data/language');

$result = $detector->detect('const greet = (name) => console.log(`Hello ${name}`);');

echo $result->getLanguage();                   // javascript
printf('%.2f', $result->getConfidence());      // 1.00
var_dump($result->isConfident());              // bool(true)
```

`detect()` returns a `DetectionResult`. `getLanguage()` returns the profile
name, or `null` when no language reaches the confidence threshold.

## Supported Languages

The bundled `data/language/` directory holds one profile file per language:

```txt
css, go, html, java, javascript, php, python, ruby, svg, twig, typescript, xml
```

The package also ships `data/languages_signatures.php`, a single file with 21
shorter profiles, including bash, c, cpp, csharp, json, kotlin, markdown, rust,
scss, sql, swift and yaml. Its profiles hold fewer signals, so they return
lower confidence scores than the per-language files.

Results from the bundled directory:

| Snippet | Language | Confidence |
| --- | --- | --- |
| `<?php echo "Hello";` | `php` | 0.98 |
| `public class Hello { public static void main(String[] args) {} }` | `java` | 1.00 |
| `{% for item in items %}{{ item.name }}{% endfor %}` | `twig` | 1.00 |
| `console.log("Hello world");` | `javascript` | 0.35 |
| `body { color: red; margin: 0; }` | `css` | 0.42 |
| `hello world foo` | `null` | 0.14 |

## Detection Results

`DetectionResult` exposes three methods:

- `getLanguage(): ?string` returns the detected profile name, or `null`.
- `getConfidence(): float` returns a score between 0.0 and 1.0.
- `isConfident(float $threshold = 0.5): bool` returns `true` when a language
  is set and its confidence reaches the threshold.

```php
$result = $detector->detect('console.log("Hello world");');

$result->getLanguage();      // "javascript"
$result->isConfident();      // false (confidence 0.35)
$result->isConfident(0.3);   // true
```

Snippets shorter than 10 characters, after trimming, return `null` with a
confidence of 0. Scores below `LanguageDetector::CONFIDENCE_THRESHOLD` (0.20)
also return `null`, with the computed confidence.

## How It Works

For each profile, the detector adds the weights of four kinds of signals:

- `markers`: strings the snippet starts with, such as `package main`. The first
  matching marker counts.
- `keywords`: strings found anywhere in the snippet, case-insensitive.
- `patterns`: regular expressions matched against the snippet.
- `negative_keywords`: strings that lower the score when found, with a
  negative weight.

The highest score becomes the result. Its confidence drops when the second
best score is close, and grows slightly with snippet length.

Before scoring, the detector runs the PHP tokenizer on snippets that contain
`<?`, `$`, `->` or `::`. When the tokens show PHP syntax, the result is `php`
with a confidence of 0.98.

## Custom Profiles

The constructor accepts a directory of profile files or a single profile file.
Each file returns an array keyed by language name:

```php
// profiles/rust.php
return [
    'rust' => [
        'markers' => ['fn main()' => 10, 'use std::' => 10],
        'keywords' => ['let mut ' => 3, 'impl ' => 3, 'println!' => 4],
        'patterns' => ['/\bfn\s+\w+\s*\(/' => 4],
        'negative_keywords' => ['function ' => -5],
    ],
];
```

```php
$detector = new LanguageDetector(__DIR__.'/profiles');

$result = $detector->detect('fn main() { let mut total = 0; println!("{}", total); }');

echo $result->getLanguage();                   // rust
printf('%.2f', $result->getConfidence());      // 1.00
```

A directory loads every `*.php` file in it. To keep the bundled languages,
copy their files into your profile directory. A path that does not exist
throws an `InvalidArgumentException`.

## Limitations

- The detector returns one language per snippet. Mixed content, such as HTML
  with inline JavaScript, resolves to the best scoring profile.
- Short snippets carry few signals and return low confidence.
- Detection is heuristic: Twig, HTML and the other languages are scored, not
  parsed.

## Contributing

Contributions of all kinds are welcome. Visit the
[project on GitHub](https://github.com/altophp/language-detector) to
[report a bug](https://github.com/altophp/language-detector/issues/new),
[suggest a feature](https://github.com/altophp/language-detector/issues/new), or
[open a pull request](https://github.com/altophp/language-detector/pulls).

Before submitting code, run:

```bash
# Runs PHP CS Fixer, PHPStan, and PHPUnit
composer qa
```

Changes to public behavior should include tests and documentation.

## Support

ALTO Language Detector is open source and independently maintained by
[Simon André](https://smnandre.dev). If it is useful to your work, you can
support its continued development through
[GitHub Sponsors](https://github.com/sponsors/smnandre).

Sharing the package or
[starring it on GitHub](https://github.com/altophp/language-detector) also helps.

## License

ALTO Language Detector is released by [ALTO PHP](https://altophp.com) under the
[MIT License](LICENSE).

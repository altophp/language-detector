# Changelog

## Unreleased

### Added

- Detect the language of a code snippet with `LanguageDetector::detect()`.
- Return the language and a confidence score from 0 to 1 in `DetectionResult`.
- Check a result against a threshold with `DetectionResult::isConfident()`.
- Confirm PHP snippets with the PHP tokenizer.
- Ship profiles for CSS, Go, HTML, Java, JavaScript, PHP, Python, Ruby, SVG, Twig, TypeScript and XML.
- Ship a single-file profile set covering 21 languages.
- Load custom language profiles from a directory or a single PHP file.

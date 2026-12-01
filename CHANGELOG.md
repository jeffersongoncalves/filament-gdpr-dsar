# Changelog

All notable changes to this project will be documented in this file.

## 2.1.1 - 2026-12-01

### Fixed

- Filament's `TextInput` now validates `string`: the slug generated from the name is a plain string (`Str::slug()` instead of a `Stringable`), and the verify action prefills `subject_id` as a string. Editing records / verifying requests no longer fails validation.

## 2.1.0 - 2026-11-17

19 languages: Arabic, Azerbaijani, Brazilian Portuguese, Chinese (Simplified), Dutch, English, French, German, Hindi, Italian, Japanese, Persian, Polish, Portuguese, Russian, Spanish, Turkish, Ukrainian and Uzbek. GDPR-specific texts (articles, lawful bases, transfer mechanisms, deadlines) are translated with each language's official GDPR terms.

## 2.0.0 - 2026-11-17

First release: laravel-gdpr-dsar in your Filament panel. Register requests for the rights of Arts. 15 to 22, verify the requester, fulfil access, portability and erasure, complete or reject the others, extend complex requests by two months (Art. 12(3)) and download exports. Overdue requests are filtered and counted. English.

## [Unreleased]

# CHANGELOG

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html)

## [0.11.4]
### Changed
* Added archive notice to readme #28658

## [0.11.3]
### Changed
* Dependencies update #28291

## [0.11.2]
### Fixed
* prevent "__translations" field from being saved as an object with an empty key, which caused errors and prevented further translation changes

## [0.11.1]
### Changed
* updated the sync values button placement so that it is rendered below the relation field instead of below its label

### Fixed
* an error caused by inserting the sync values button into the wrong parent element

## [0.11.0]
### Added
* Issue templates
* Dependabot
* Flotiq logo and collaboration section in readme
* License
* GitHub check actions
* Information about DeepL configuration to readme

## [0.10.1]
### Fixed
* fix infinite rerendering when changing content type in plugin settings causing "Maximum call stack size exceeded" error #27794

## [0.10.0]
### Changed
* now translation do not preserve unique settings #27394

## [0.9.3]
### Fixed
* language tabs sticky positioning when there is flotiq information banner #27326

## [0.9.2]
### Added
* opening version diff and edit relation modals with currently editing main form language #27327

## [0.9.1]
### Fixed
* language tabs sticky positioning when there is information about plan limit reached #27326
* default language settings validation #27326

## [0.9.0]
### Added
* DeepL configuration #27326
* sync button with default for relation field #27326

### Changed
* improve ui/ux #27326

## [0.8.5]
### Added
* RTL support for arabic language #27338

## [0.8.4]
### Changed
* refactor form events to use new form API #27220

## [0.8.3]
### Changed
* tab with last edited language is selected after object save #27177

### Fixed 
* remove warning about missing translations for internal content types if all content types was selected in settings #27177

## [0.8.2]
### Added
* Montenegrin language

## [0.8.1]
### Added
* compatibility to newest Flotiq form api

## [0.8.0]
### Changed
* plugin adapted to new form API #26710

## [0.7.0]
### Added
* plugin will now listen to event form other plugins for updating translations #26441

### Changed
* renamed event about newly added translations #26441

## [0.6.1]
### Fixed
* list translations are saved with wrong field name #26686

## [0.6.0]
### Added
* sending event to other plugins about newly added translations #26528

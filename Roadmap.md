## 2.2

- Refactoring

    - [x] Improve code formatting to be more Pythonic
    - [x] Move to a general "providers" approach, ej: different providers (Google, Lingva) provide different functionality for Dialect in the same python module (Translation, TTS, etc).
    - [x] Make possible to have different "engines", current libsoup code should be moved to the "HTTP engine"

- [x] Rework TTS system to use libsoup
- [x] Support Lingva TTS

## Potential Future Versions

- Dictionary definitions

- Document translation
  
  Make our own implementation so it works with all the services or only support services that provide this feature.

- Offline translation

- Scraping engine

- Image (OCR) translation
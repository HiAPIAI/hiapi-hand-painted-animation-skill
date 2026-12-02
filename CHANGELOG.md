# Changelog

## 0.1.1 - 2026-12-02

- Fix: `minimax-music-1.5` only accepts a 10–300 character prompt and 10–600 character lyrics (the API rejects anything outside). 0.1.0 sent any length, so a normal full-song lyric sheet failed after submission. make-song.mjs now checks both lengths before calling and suggests `minimax-music-2.6` for longer lyrics. The default models (`minimax-music-2.6,lyria-3.5`) are unchanged.

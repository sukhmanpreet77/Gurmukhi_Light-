# Gurmukhi Light (ਗੁਰਮੁਖੀ ਰੌਸ਼ਨੀ)

A free, open-source tool that creates post-ready Punjabi captions in Gurmukhi script, with Roman transliteration, English meaning, and hashtags.

## Why this exists

Most caption and social-media tools are English-first. Punjabi creators who post in Gurmukhi often have to write captions manually, transliterate them themselves, and guess at hashtags. Gurmukhi Light fills that gap with a simple, respectful, Punjabi-first caption generator that anyone can use or contribute to.

## Features

- 80 hand-written captions across 10 themes: Chardi Kala, New Year (ਨਵਾਂ ਸਾਲ), Khalsa, Shaheedi (martyrdom remembrance), Roshni (light), Saver (morning), Shukrana (gratitude), Seva (service), Mehnat (hard work), and Shanti (peace)
- A daily "Aaj di caption" (today's caption)
- Filter by theme and search the library
- One-tap copy, post-ready for Facebook, Instagram, and WhatsApp, with toggles for transliteration, English meaning, emoji, and hashtags
- Heart favourites and download them as a .txt file
- Build your own caption with a tappable Gurmukhi letter pad — no Punjabi keyboard needed
- No account, no tracking; a single self-contained `index.html`
- Caption data also kept in plain JSON (`data/captions.json`) so contributors can add lines easily

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000

## Contributing

Add captions to `data/captions.json`. Each caption needs:

```json
{
  "theme": "chardi",
  "gurmukhi": "ਚੜ੍ਹਦੀ ਕਲਾ, ਹਰ ਸਵੇਰ ਨਵੀਂ ਰੌਸ਼ਨੀ",
  "transliteration": "Chardi Kala, har sawer naveen roshni",
  "english": "Chardi Kala — new light every morning."
}
```

Please only contribute original lines or lines you have the right to share. Do not add copyrighted lyrics or long quotations.

## Roadmap

- More themes: family, farming, travel, Canada/Punjab diaspora life
- Caption image maker with sunrise and nature backgrounds
- Community caption submissions with review

## Licence

MIT — see `LICENSE`.

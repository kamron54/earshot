# Earshot

A daily guess-the-language-by-ear game. Hear a short clip, type the language, and get family-tree feedback on each guess until you find it. There's also **Quick 5**: five clips that get harder, one guess each, with partial credit for close guesses.

Play it at **https://kamron54.github.io/earshot/**

This is a test version with 27 languages.

## Credits

- **Recordings:** [FLEURS](https://huggingface.co/datasets/google/fleurs) by Google, used under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Clips were trimmed and volume-adjusted. Conneau et al. (2022), "FLEURS: Few-shot Learning Evaluation of Universal Representations of Speech", [arXiv:2205.12446](https://arxiv.org/abs/2205.12446).
- **Language families and locations:** [Glottolog](https://glottolog.org) (Hammarström, Forkel, Haspelmath & Bank), used under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Maps:** made from [Natural Earth](https://www.naturalearthdata.com) data (public domain).
- **Speaker numbers:** mostly Ethnologue (2026), rounded.

## Files

- `index.html`: the whole game
- `clips/<language>.mp3`: each language's clips joined into one file; the game plays the right piece of it
- `maps/<language>.svg`: the map on the reveal screen

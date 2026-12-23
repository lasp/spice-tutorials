# spice-tutorials

Hands-on tutorials for NASA/NAIF's SPICE toolkit in Python (SpiceyPy): primer
slide decks, guided NAIF readings and runnable Jupyter notebooks, using MAVEN as a worked example.
Developed at LASP for LASP SPICE Tutorials, a workshop series on NAIF SPICE for LASP
developers (seven biweekly sessions).

**Course site:** <https://lasp.github.io/spice-tutorials/> (course plan and slide decks)

## Contents

| Path | What |
|---|---|
| `course-plan.qmd` | Session-by-session syllabus, hosting and logistics |
| `slides/` | One Quarto (reveal.js) primer deck per session, ending with a reading map |
| `notebooks/` | Homework notebooks, runnable in Colab or Binder |
| `spicetutorials/` | Small helper package: downloads and caches NAIF kernels |
| `kernels/` | Meta-kernels; kernel files are downloaded, not committed |

## Build the site

```bash
pip install quarto-cli -r requirements.txt
python -c "from spicetutorials import kernels; kernels.generic()"   # LSK, PCK, de440s into kernels/
quarto preview            # live preview
quarto render             # full site into _site/
```

## License

MIT. See [LICENSE](LICENSE).

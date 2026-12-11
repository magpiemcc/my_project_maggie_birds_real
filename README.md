# Bird Diversity in NYC

**How trees and green infrastructure affect bird diversity in NYC.**

Project website by Maggie.

[![Website](https://img.shields.io/badge/Website-GitHub%20Pages-244b38)](https://magpiemcc.github.io/my_project_maggie_birds/)
[![Interactive map](https://img.shields.io/badge/Explore-Interactive%20Map-58865b)](https://magpiemcc.github.io/my_project_maggie_birds/map.html)
[![Notebook](https://img.shields.io/badge/Analysis-Jupyter%20Notebook-orange)](https://magpiemcc.github.io/my_project_maggie_birds/birds_final_project.html)

## Project overview

This project explores the relationship between bird diversity, street trees, and green infrastructure across New York City. Bird diversity is measured as the number of bird species observed in each census tract using eBird data.

The project description specifies a 200-foot buffer around census tracts and a focus outside parks. Census tracts with more than 30% park area are excluded. Green infrastructure is limited to infrastructure with a green component; concrete-only bioswales are not included.

## Research questions

- How are street-tree count and tree diversity related to bird diversity?
- What tree species or genera are present in the study areas?
- How does green infrastructure count relate to bird diversity?

## Data sources

- **Bird observations:** [eBird](https://ebird.org/)
- **Green infrastructure:** NYC Department of Environmental Protection (NYC DEP) Green Infrastructure data
- **Street trees:** 2015 NYC Street Tree Census data

## Repository contents

```text
my_project_maggie_birds/
├── _quarto.yml
├── index.qmd
├── map.qmd
├── styles.scss
├── README.md
├── requirements.txt
├── .gitignore
├── birds_final_project.ipynb
├── nyc_bird_map.html
├── images/
└── docs/                  # Generated website output for GitHub Pages
```

## Run the website locally

1. Install [Quarto](https://quarto.org/docs/get-started/).
2. Create and activate a Python environment.
3. Install the packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Render the website:

   ```bash
   quarto render
   ```

5. Preview it locally:

   ```bash
   quarto preview
   ```

The rendered site is written to `docs/`.

## Re-running the analysis notebook

The notebook includes local paths to the original datasets on the author's computer. To re-run it on another computer, download the source datasets from their providers and update those paths in the notebook first. Website rendering is configured not to re-execute the notebook, so the website build does not require those source data files.

## Publish with GitHub Pages

1. Create a GitHub repository named `my_project_maggie_birds`.
2. Replace every `magpiemcc` placeholder in `_quarto.yml` and this README with your GitHub username.
3. Commit and push the project files to the repository's `main` branch.
4. Run `quarto render` and commit the generated `docs/` folder.
5. In the repository, open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**, select `main`, and select `/docs` as the folder.
7. Save. Your site should be available at:

   `https://magpiemcc.github.io/my_project_maggie_birds/`

## Notes

- `nyc_bird_map.html` is the saved Folium map copied into this project.
- The notebook was renamed to `birds_final_project.ipynb` and its trailing template YAML cell was replaced with Quarto metadata at the top.
- The website is configured with `execute: enabled: false` because the notebook references local source-data paths. Update those paths and enable execution only if you want to rebuild the analysis outputs.

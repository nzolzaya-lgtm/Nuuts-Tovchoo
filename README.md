# Нууц Товчооны Аялал · The Secret History Journey

A complete bilingual Streamlit reading companion based on the medieval Secret History of the Mongols. It uses original educational retellings and numbered section references, rather than reproducing a modern translation in full.

## Included

- All 12 chapter guides following the boundaries of the linked Damdinsüren edition.
- 48 expanded bilingual story panels; about 422–477 English words per chapter, with natural Mongolian summaries.
- 26 character profiles and a Follow a person view linking selected important episodes.
- 31 documented family, alliance, rivalry, and anda relationships, filtered by chapter.
- 36 chapter quiz questions with explanations and 12 What happens next activities.
- 22 glossary entries, eight approximate place reference points, and a story-order timeline.
- Six embedded credited images: four modern landscape/text-page images and two later imperial portrait depictions.
- Reading marks, quiz results, a progress chart, JSON export/import, and a learning-dataset download.
- English/Mongolian controls, large names, source links, mobile-responsive layout, dark blue/gold styling, and readable light story panels.

All 282 section numbers route to their containing chapter guide. This does not mean the app includes a separate full-text transcription of each section. The timeline follows section order, not invented calendar dates. Character chapter lists are selected important episodes, not exhaustive name-frequency indexes. Relationship filters reflect the selected episode groups; they are not a complete year-by-year social network.

## Upload to GitHub and Streamlit

1. Download and extract Nuuts_Tovchoo_GitHub_Upload.zip.
2. Create a new GitHub repository for this book app, for example nuuts-tovchoo-journey.
3. Upload app.py and requirements.txt to the repository root. Keep those exact filenames. The ZIP also includes this README and optional .streamlit/config.toml.
4. In Streamlit Community Cloud, create an app from that repository. Set the main file to app.py and use Python 3.12.

The running app requires only app.py and requirements.txt. All text, styles, and image bytes are embedded in app.py, so there are no local asset or dataset paths to break after uploading. No API key, Folium, streamlit-folium, database, or account system is needed. This new app is separate from the previous Khaan Journey project.

## Run locally

Use Python 3.12 and run:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Requirements are pinned to Streamlit 1.50.0, Plotly 6.3.1, pandas 2.3.3, and NumPy 2.3.x. Runtime checks cover Python 3.12 and 3.14.

## Reading and source notes

The named Mongolian edition supplies chapter boundaries and section references. Source links also include John C. Street's romanized text, Western Washington University's scholarly introduction, and a National University of Mongolia research paper. The source page links each reading reference. Medieval narrative, legend, and interpretation are visibly distinguished.

The summaries are original educational retellings, not quotations or a facsimile of a modern translation. They avoid invented dialogue, exact motives, and unsupported dates. The app notes disputed chronology, Jochi's paternity, foster versus biological family relationships, and the difference between commander Khubilai and the later emperor. Legendary ancestry is labelled. Chapter 12 does not repeat problematic narrative dates as established modern chronology, identify a confirmed burial place, or present Tolui's ritual episode as a medical explanation.

Map pins are approximate modern geographic reference points. They do not show imperial borders, exact camps, battle routes, or a confirmed grave. UNESCO place pages supply geographic and cultural context; a tentative-list record is not a World Heritage inscription. The map's geographic outlines load online; coordinate descriptions remain available if they cannot load. Optional web fonts also load online. Images and reading content are available without runtime image downloads.

## Image credits

Detailed captions, source URLs, creator names, licences, modifications, and SHA-256 checksums are in assets/nuuts_image_manifest.json, assets/profile_image_manifest.json, and data/history.json, and are visible in the app.

- Onon panorama: Chinneeb, CC BY-SA 3.0; resized for the hero.
- Burkhan Khaldun: Ganzorig Gavaa, CC BY-SA 2.0.
- Orkhon River: Brücke-Osteuropa, public domain; a modern landscape, not a medieval scene.
- Secret History text page: a 1908 Chinese-character printed re-edition, public domain; it is not the lost medieval original.
- Chinggis and Ögedei: later Yuan imperial album depictions, public domain; unknown artist, National Palace Museum, Taipei, digitization via Shuge/Wikimedia Commons. They do not prove an exact personal likeness.

Other profiles use name monograms explicitly labelled as such. No AI-generated faces or invented historical photos are included.

## Learning progress

Progress stays in the current Streamlit session. Export the progress JSON to retain it across sessions or server restarts, then import it on the My learning page. Import validates the file, allowed chapters, and answer values and recalculates quiz scores. A reading mark is separate from a quiz result. There is no server-side account or permanent progress database.

## Edit and rebuild

The full project ZIP includes editable source:

- scripts/app.template.py: interface.
- model.py: search, section navigation, graph layout, quiz scoring, progress validation.
- data/chapters_*.json: original bilingual chapter retellings and questions.
- data/people_glossary.json: profiles, relationships, glossary.
- scripts/core_data.py: source notes and geographic reference points.
- assets/: credited images and image manifest.
- scripts/build.py: generates the standalone app and matching browser edition.

```bash
python scripts/build.py
python -m unittest discover -s tests -q
```

See VERIFICATION.md for test coverage and limitations. Native app tests verify interactions and structure; historical interpretations remain open to source review.

# Fieldnote — visual vocabulary studio

A Perchance-based image-to-learning-page app. Static interface styles and behavior live in `fieldnote.css` and `fieldnote.js`; HTML component structure lives in `index.html`; Perchance imports/site metadata live in `main.pjs`.

## Features
- User selects a magazine/photo image. Perchance's vision-capable AI text plugin identifies everyday objects, writes beginner-friendly notes, and estimates percentage bounding boxes. Preview is resized/compressed in-browser before calling the Perchance AI plugin. Output is validated/normalized before storing.
- Drawing a box around an object in Edit mode sends a cropped, red-box-highlighted image to Perchance AI vision; the suggested name/category/pronunciation/description/fact pre-fill the Add object dialog for the user to check, edit and save (blank manual entry if identification fails).
- Interactive numbered object boxes; users can edit labels/facts, add/remove objects, and draw/resize boxes. Selecting an object marks it explored.
- Browser-native speech with Listen acting as a play/pause/resume toggle for the selected object (Stop untouched), 20 interface voice-language choices, on-demand Perchance AI lesson translation and object Q&A.
- Per-browser local persistent library via IndexedDB-backed `kv-plugin`, search, and JSON backup export/import.

## Data / privacy
Images and saved pages remain in the visitor's browser storage; image pixels are sent to Perchance's AI text plugin for vision analysis and lesson translations/questions are sent to that plugin when requested. No third-party services or app-owned server are used. Library export is user-triggered.

## Limits / accuracy
AI detections and box estimates can miss/merge objects or be imprecise. The object editor supports correction. Speech uses browser/device-installed voices. Language translation and object discussion use the Perchance AI text plugin.

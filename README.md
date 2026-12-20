# CityLens · العين

**An illustrated panorama of Al Ain, United Arab Emirates**  
Arabic and English · Early prototype · Version 0.1

What can a visitor learn from the profile of a tower or the path of water through a palm grove? CityLens connects visible architectural details to short stories about the city. The first experiment takes visitors through three places in Al Ain.

## Try the tour

Download the project and open `index.html` in a modern browser. No installation, account or API key is required. The interface starts in Arabic. Choose **English** to switch languages.

1. Drag across the scene or select a stop. The panorama wraps horizontally.
2. Select the **+** on a landmark to read about a detail. The controls below the scene pan, zoom and reset the view.
3. Use the visitor guide link for historical context or open a place search in Google Maps. These external links require internet access.
4. Choose **Try a local 360° photo** to preview a full 2:1 panoramic JPG, PNG or WebP up to 25 MB. The viewer decodes it in memory. It does not upload or save your photo. Choose **Back to tour** to return.

Keyboard controls work when the panorama has focus. Use the arrow keys to pan, + and − to zoom, Home to reset and Escape to close a note.

## Three places to explore

| Stop | Look for | Reference |
| --- | --- | --- |
| قلعة الجاهلي · Al Jahili Fort | The stepped outline of the round tower | [Experience Abu Dhabi](https://visitabudhabi.ae/en/things-to-do/culture/heritage/al-jahili-fort) |
| واحة العين · Al Ain Oasis | A falaj irrigation channel between date palms | [Experience Abu Dhabi](https://visitabudhabi.ae/en/things-to-do/nature-and-wildlife/natural-wonders/al-ain-oasis) |
| قصر المويجعي · Qasr Al Muwaiji | Corner towers and mudbrick walls | [Experience Abu Dhabi](https://visitabudhabi.ae/en/things-to-do/culture/heritage/qasr-al-muwaiji/) |

## What the prototype represents

The three scenes are original drawings generated in the browser using Canvas. Their sequence, geometry, colours and viewpoints are illustrative. They do not document the actual sites, provide directions or reconstruct any specific historical period. The photo preview is a flat wraparound viewer with vertical panning. It does not correct spherical distortion.

## Next steps

- Record permission-cleared panoramas with capture date, camera position, heading, authorship and usage rights.
- Verify architectural descriptions with local heritage specialists and add citations to individual details.
- Compare historic and present-day views only where dated evidence supports the alignment.

## Development

All styles, translations, illustrations and interaction logic are in `index.html`. Edit the `places` array for bilingual copy and hotspot positions. The `art` function draws the continuous strip. The `render` function handles the viewport and wrapping.

For a quick check, visit all three stops on a phone and a desktop, open each note, switch languages and pan across the seam. Try a local 2:1 panorama and then a non-panoramic file to check the error message.

This prototype does not include a software license. The project owner can select a license before inviting reuse. Third-party references retain their respective rights.

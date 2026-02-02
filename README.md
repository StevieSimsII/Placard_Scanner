# DOT Placard Scanner

A mobile-first Progressive Web App for scanning DOT hazmat placards and looking up UN/NA numbers to retrieve hazardous material information, safety pictograms, and Safety Data Sheet links.

##  Live Demo

[**Launch Placard Scanner**](https://steviesims.github.io/Placard_Scanner/)

## Features

-  **Camera Capture & OCR** - Photograph placards and automatically extract UN numbers using Tesseract.js
-  **Manual Entry** - Enter any 4-digit UN/NA number directly
-  **Multi-Source Lookup** - Local database + ERG API + PubChem API fallback
-  **Hazard Information** - Hazard class, pictograms, meanings, and precautions
-  **SDS Links** - Direct links to Safety Data Sheets from multiple sources
-  **Share/Export** - Email or copy details to clipboard
-  **Dark/Light Theme** - Toggle between themes with persistence

## Supported UN Numbers

The app includes a local database of 90+ common hazardous materials including:
- Flammable liquids (Gasoline, Diesel, Acetone, Ethanol)
- Compressed gases (LPG, Propane, Hydrogen, Oxygen)
- Corrosives (Sulfuric Acid, Hydrochloric Acid, Sodium Hydroxide)
- Toxic substances (Chlorine, Ammonia, Hydrogen Sulfide)
- Batteries (Lead-acid, Lithium-ion)
- And many more...

For UN numbers not in the local database, the app queries external APIs and provides direct lookup links.

## Usage

1. **Camera Mode**: Tap "Start Camera", align the placard in the guide box, and capture
2. **Manual Mode**: Enter the 4-digit UN/NA number and tap "Look Up"
3. **View Results**: See hazard info, pictograms, and access SDS links
4. **Share**: Email details or copy to clipboard

## Technical Details

- Pure HTML, CSS, and vanilla JavaScript (no build tools required)
- Uses Tesseract.js for OCR
- Mobile-first responsive design
- PWA-ready with offline-capable local database

## Data Sources

- Local UN Numbers database
- [Canada ERG API](https://wwwapps.tc.gc.ca/Saf-Sec-Sur/3/erg-gmu/)
- [NIH PubChem](https://pubchem.ncbi.nlm.nih.gov/)
- [CAMEO Chemicals (NOAA)](https://cameochemicals.noaa.gov/)

## License

MIT License - Feel free to use, modify, and distribute.

---

**Disclaimer**: This app is for informational purposes only. Always consult official Safety Data Sheets and follow proper hazmat handling procedures.

# SkopjeYEAH - New Features Implementation

## Overview
This document outlines the new features added to the SkopjeYEAH application for enhanced accessibility, customization, and data integration.

## New Features

### 1. **Multi-Language Support** 🌍
- **Languages Supported**: English, Macedonian (Македонски), and Albanian (Shqip)
- **Location**: Settings page → Language section
- **Implementation**: 
  - Full internationalization (i18n) system via `i18n.js`
  - All UI text translated to three languages
  - Persistent language selection (saved in localStorage)
  - Real-time page updates when language changes

### 2. **Text Size Adjustment** 📏
- **Options**: Small, Normal, Large, Extra Large
- **Location**: Settings page → Text Size section
- **Implementation**:
  - Adjustable base font size with CSS variables (`--base-font-size`)
  - All typography scales proportionally
  - Persistent setting (saved in localStorage)
  - Responsive design maintained at all sizes

### 3. **Pin Type Toggle System** 📌
- **Types**: 
  - Landfills (♻️ recycling symbol)
  - Dumpsters (🗑️ trash can)
- **Location**: Settings page → Pin Types to Display section
- **Implementation**:
  - Real-time show/hide of pin types on maps
  - Toggle-based controls
  - Visual feedback with checkboxes
  - Settings persist across sessions

### 4. **Pin Image Icons** 🖼️
- **Replaced**: Emoji pins with custom SVG icons
- **Icon Assets**:
  - `pin-landfill.svg` - Green pin with recycling symbol
  - `pin-dumpster.svg` - Blue pin with trash can symbol
  - `pin-aq-good.svg` - Green pin with checkmark (for air quality)
- **Benefits**:
  - Professional appearance
  - Better visibility
  - Consistent styling
  - Easy customization

### 5. **Multi-Source Air Quality API Integration** 🌡️
- **Supported Data Sources**:
  - **Public Stations** - WAQI (World Air Quality Index) API
  - **Private Stations** - OpenWeather Pollution API
  - **City Managed Stations** - Local city API (customizable)
  
- **Location**: Settings page → Air Quality Data Sources section
- **Features**:
  - Toggle each data source independently
  - Combined data visualization on map
  - Color-coded AQI indicators
  - Source attribution
  - Automatic fallback handling

- **Implementation** (`airQualityAPI.js`):
  ```javascript
  // Fetch from multiple sources
  await aqiManager.fetchAllStations(bounds);
  
  // Check user preferences
  if (sources.public) { /* fetch WAQI data */ }
  if (sources.private) { /* fetch OpenWeather data */ }
  if (sources.cityManaged) { /* fetch city API data */ }
  ```

### 6. **Settings Page Enhancements** ⚙️
New UI components for settings management:
- **Styled Toggle Switches** for pin types and data sources
- **Button Groups** for language and text size selection
- **Active State Indicators** showing current selections
- **Responsive Layout** for mobile and desktop

## File Structure

### New Files Created:
```
├── i18n.js                 # Internationalization system (translations + settings management)
├── airQualityAPI.js        # Multi-API air quality data handler
├── pin-landfill.svg        # Landfill pin icon
├── pin-dumpster.svg        # Dumpster pin icon
└── pin-aq-good.svg         # Good AQI pin icon
```

### Modified Files:
```
├── index.html              # Added i18n script, translations
├── settings.html           # Complete redesign with new settings panels
├── AirQuality.html         # Multi-API integration, i18n support
├── Track.html              # i18n translations
├── script.js               # Pin visibility control, i18n integration
├── style.css               # Settings UI styles, responsive design
```

## Usage Guide

### For Users

#### Changing Language
1. Navigate to **Settings**
2. Click on preferred language: English, Macedonian, or Albanian
3. Entire app updates instantly
4. Choice is saved automatically

#### Adjusting Text Size
1. Go to **Settings**
2. Select desired size: Small, Normal, Large, or Extra Large
3. All text throughout app adjusts proportionally
4. Setting persists on next visit

#### Managing Pin Visibility
1. Open **Settings**
2. Under "Pin Types to Display", toggle Landfills and/or Dumpsters
3. Map updates immediately showing/hiding selected types

#### Customizing Air Quality Data
1. Navigate to **Settings**
2. Under "Air Quality Data Sources", choose which sources to display:
   - Public Stations (WAQI official monitors)
   - Private Stations (crowdsourced data)
   - City Managed Stations (local government sensors)
3. Map on Air Quality page reflects selections

### For Developers

#### Adding New Translations
1. Open `i18n.js`
2. Add new key-value pairs to each language object
3. Use in HTML: `<element data-i18n="keyName">Default Text</element>`
4. Use in JS: `window.i18n.t('keyName')`

#### Customizing Font Sizes
In `style.css`, modify font size map:
```css
:root {
  --base-font-size: 16px; /* Modified by i18n */
}
```

#### Adding New Air Quality Sources
1. Extend `airQualityAPI.js` with new fetch method
2. Add source toggle to `settings.html`
3. Update `fetchAllStations()` to include new source

#### Adding New Pin Types
1. Create SVG icon file (`pin-newtype.svg`)
2. Update `script.js` createPinIcon() function
3. Add toggle in `settings.html`
4. Update `i18n.js` with translations

## API Keys Required

### WAQI (World Air Quality Index)
- **Current**: `920a3bd0416aa65f6fde1957372621a3a4013597`
- **Get yours**: https://aqicn.org/api/

### OpenWeather (Optional for private station data)
- **Get here**: https://openweathermap.org/api/air-pollution
- **Location**: `airQualityAPI.js` line 6
- **Set**: `this.openWeatherKey = 'YOUR_KEY'`

### City API (Optional for city-managed stations)
- **Endpoint**: Replace `/api/city-stations` in `airQualityAPI.js`
- **Format**: Return array of station objects with `id`, `name`, `latitude`, `longitude`, `aqi`

## Local Storage Keys

The following settings are persisted:
- `i18n_language` - Selected language (en/mk/sq)
- `i18n_fontSize` - Selected font size (small/normal/large/extra-large)
- `pinVisibility` - JSON object with landfill/dumpster visibility
- `aqiSources` - JSON object with public/private/cityManaged source settings

## Accessibility Features

✅ Multi-language support for diverse user base
✅ Adjustable text sizes for visually impaired users
✅ Clear visual indicators for toggles and selections
✅ Keyboard-friendly navigation
✅ Semantic HTML structure
✅ Color-coded AQI indicators

## Browser Compatibility

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari 14+, Chrome Mobile)

## Performance Considerations

- i18n translations loaded once on page init
- Font size adjustments use CSS variables (instant update)
- API calls cached appropriately
- Settings stored in localStorage (no backend required)

## Future Enhancements

- [ ] Add more languages (Serbian, Greek, etc.)
- [ ] Support for right-to-left (RTL) languages
- [ ] Custom API endpoint configuration UI
- [ ] Import/export settings
- [ ] Settings sync across devices
- [ ] Theme switcher (dark/light mode)
- [ ] Accessibility audit and WCAG compliance

## Testing

### Language Switching
```javascript
window.i18n.setLanguage('mk'); // Switch to Macedonian
window.i18n.setLanguage('sq'); // Switch to Albanian
window.i18n.setLanguage('en'); // Switch to English
```

### Font Size Testing
```javascript
window.i18n.setFontSize('small');
window.i18n.setFontSize('extra-large');
```

### Pin Visibility
```javascript
window.i18n.setPinVisibility({landfill: false, dumpster: true});
```

### AQI Sources
```javascript
window.i18n.setAqiSources({public: true, private: false, cityManaged: true});
```

## Support

For issues or questions about new features, please:
1. Check browser console for errors
2. Verify localStorage is enabled
3. Clear cache and reload page
4. Check API key validity
5. Contact development team

---

**Version**: 2.0.0  
**Last Updated**: April 2026  
**Status**: Production Ready

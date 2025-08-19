# POC Banner App

## Overview
POC Banner App is a standalone desktop application built with Electron.js, designed for *Mount & Blade II: Bannerlord* players to edit and manage large JSON configuration files for the POC Color Randomizer mod. The app allows users to customize kingdom, clan, player, and companion banner and shield codes offline, supporting JSON files up to 50MB+ with local processing for efficiency and privacy.

## Features
- **Completely Offline**: No internet connection required, ensuring data privacy and fast processing.
- **Large File Support**: Handles JSON files up to 50MB+ with drag-and-drop or file browsing.
- **Comprehensive Editing**:
  - Edit **Kingdom** names and banner codes, including combat banners.
  - Customize **Clan** names, banner codes, shield codes, and hero combat banners.
  - Modify **Player** names, banner codes, and shield codes.
  - Manage **Companions** with individual names, banner codes, and shield codes, with the ability to add new companions.
- **File Management**:
  - Update and save changes to the JSON file.
  - Download the modified JSON file.
  - Create a backup of the original JSON file.
  - Reset all fields to start fresh.
- **User-Friendly Interface**: Intuitive drag-and-drop interface with real-time file size and data stats (e.g., number of kingdoms, clans, and units).

## Prerequisites
- **Operating System**: Windows, macOS, or Linux.
- **Node.js**: Required for development and building the Electron app.
- **Electron.js**: The app is built using Electron for cross-platform desktop functionality.
- A valid JSON configuration file for the POC Color Randomizer mod.

## Installation
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/yourusername/poc-banner-app.git
   cd poc-banner-app
   ```
2. **Install Dependencies**:
   ```bash
   npm install
   ```
3. **Run the App**:
   ```bash
   npm start
   ```
4. **Build for Distribution** (optional):
   To create a distributable executable for your platform:
   ```bash
   npm run build
   ```
   This will generate platform-specific binaries in the `dist` folder using Electron Builder.

## Usage
1. Launch the POC Banner App.
2. Load a JSON file by dragging and dropping it into the designated area or clicking to browse.
3. View file statistics (size, kingdoms, clans, units) in the interface.
4. Edit fields for:
   - **Kingdom**: Name, banner code, and combat banners.
   - **Clan**: Name, banner code, shield code, combat banners, and hero combat banners.
   - **Player**: Name, banner code, and shields.
   - **Companions**: Add or edit companion names, banner codes, and shields.
5. Save changes:
   - Click **Update JSON** to modify the loaded file.
   - Click **Download JSON** to export the edited file.
   - Use **Backup Original** to save a copy of the original JSON file before changes.
   - Click **Reset All** to clear all fields and start over.

## File Format
The app expects a JSON file compatible with the POC Color Randomizer mod for *Mount & Blade II: Bannerlord*. Ensure your JSON file includes the necessary structure for kingdoms, clans, players, and companions. Example structure:
```json
{
  "Kingdoms": [
    {
      "Name": "Kingdom Name",
      "BannerCode": "banner_code_here",
      "CombatBanners": ["banner1", "banner2"]
    }
  ],
  "Clans": [
    {
      "Name": "Clan Name",
      "BannerCode": "banner_code_here",
      "ShieldCode": "shield_code_here",
      "CombatBanners": ["banner1"],
      "HeroCombatBanners": ["hero_banner1"]
    }
  ],
  "Player": {
    "Name": "Player Name",
    "BannerCode": "banner_code_here",
    "Shields": ["shield1", "shield2"]
  },
  "Companions": [
    {
      "Name": "Companion Name",
      "BannerCode": "banner_code_here",
      "Shields": ["shield1"]
    }
  ]
}
```

## Development
- **Technologies Used**:
  - **Electron.js**: For cross-platform desktop application development.
  - **HTML/CSS/JavaScript**: For the user interface and logic (based on `POC_Banner_App.html`).
- **Contributing**:
  1. Fork the repository.
  2. Create a feature branch (`git checkout -b feature/new-feature`).
  3. Commit your changes (`git commit -m "Add new feature"`).
  4. Push to the branch (`git push origin feature/new-feature`).
  5. Open a pull request.
- **Scripts**:
  - `npm start`: Run the app in development mode.
  - `npm run build`: Build the app for distribution.
  - `npm test`: Run tests (if added).

## Known Issues
- Large JSON files (>50MB) may cause performance issues on low-end systems.
- Ensure the JSON file is valid and follows the expected structure to avoid parsing errors.

## License
This project is licensed under the MIT License. See the `LICENSE` file for details.

## Contact
For issues, suggestions, or contributions, please open an issue on the [GitHub repository](https://github.com/yourusername/poc-banner-app) or contact the maintainer at [your.email@example.com].
# Celestial-Forecast: Human Design Transits Tracker

**Celestial-Forecast** is an open-source Electron app for tracking transits in the Human Design System. Monitor planetary movements and gate activations with real-time notifications for line changes. Perfect for Human Design enthusiasts, astrologers, and cosmic explorers, this app runs on Windows, macOS, and Linux.

Celestial-Forecast Screenshot - https://ibb.co/9H879TWp 
*Track Human Design transits with an intuitive interface.*

## ✨ Features
- **Real-Time Transit Tracking**: Stay updated on Human Design gate and line transits with precise timing.
- **System Notifications**: Receive alerts when lines change, with customizable notification sounds. See example -- https://ibb.co/V0NDL51g.  
- **Cross-Platform**: Compatible with Windows, macOS, and Linux.
- **Open-Source**: Free to use, modify, and contribute to under the [MIT License](#license).
- **Custom Builds**: Generate DMG or EXE installers for easy distribution.

## 🚀 Getting Started

### Prerequisites
- **Node.js**: Install Node.js (includes npm) from [nodejs.org](https://nodejs.org/en/download).

### Installation
1. **Download Celestial-Forecast**:
   - Click the green "CODE" button on the [GitHub repository](https://github.com/tutucea/maya-forecast) and select "Download ZIP".
   - Or clone the repository:  
     ```bash
     git clone https://github.com/tutucea/maya-forecast.git
     ```
2. **Navigate to the Project Folder**:
   - Open a terminal (or Command Prompt on Windows) and navigate to the project directory:  
     ```bash
     cd celestial-forecast
     ```
     *Note: Replace `celestial-forecast` with the actual folder name if different.*

3. **Install Dependencies**:
   - Run the following command to install required packages (ignore any deprecated warnings):  
     ```bash
     npm install
     ```

4. **Start the Application**:
   - Launch the app with:  
     ```bash
     npm start
     ```

5. **Optional: Build a DMG/EXE**:
   - To create an installer, run:  
     ```bash
     npm run dist
     ```
     or
     ```bash
     npm run build
     ```
   - Find the DMG (macOS) or EXE (Windows) in the `dist` or `build` folder and install it.

6. **Planet Data**:
   To pull data for the planet simply click on the symbol of the planet (eg. ☉ or ☽ )With local time, UTC and a few others( this can be customized where you can add your preference by editing "schedule-popup.html"). Type this if you simply updating only the new files for timezones to work correctly.
   ```bash
   npm install luxon
   ```
   https://ibb.co/LD8mXJ7J or https://ibb.co/Kx2hjh8S

8. ### Accuracy 
Please let me know if you see any discrepancies but before check this [Swiss Ephemeris - Swetest](https://www.astro.com/swisseph/swetest.htm)  or 
[JPL Horizons](https://ssd.jpl.nasa.gov/horizons/)

### Linux (Ubuntu) Users
If you see a `chrome-sandbox` error (e.g., [this error](https://pastebin.com/8kZ6Uwnp)), run this before `npm start`:
```bash
cd node_modules/electron/dist/
sudo chown root chrome-sandbox && sudo chmod 4755 chrome-sandbox
```
### Notes
If you wish to change the notification sound, create a folder named "sounds" inside the directory where all the files are located, and place a file named notification.mp3 inside it.
You can also use your own notification sound—just make sure to name it notification.mp3.
I've added notifications for when the transitional profiles are happening as in 1/4, 2/5.... I haven't tested to see if they correct .. also if they too annoying they can be removed. Notification for when the "Great Mutation" happens also added.


Every time you want to run the program, open a terminal and navigate to the project directory:
```bash
cd /celestial-forecast
npm start
```

I update the look occasionally and refresh the dates and times for all crossings when they are about to expire.
Gate 30 line 2 (direct) and 30.1 (retrograde) had the wrong longitude — now fixed.

Moon followers i have created moon_schedule.ics that can be loaded  with iCal or Google calendar and create your own allerts etc :)

If you are looking for Pluto, Neptune , Uranus 1781 to 2000  follow this link https://github.com/tutucea/human-design-transit-archive  as i moved them there to have a place of their own.

Buy me a beer [via PayPal](https://paypal.me/EJohnson275)






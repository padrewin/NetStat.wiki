# 📡 NetStat – Wiki

Welcome to the official wiki for **NetStat**, a macOS menubar utility that shows your live internet usage with beautiful real-time graphs. Simple, useful, and native-looking.

---

# 🧠 What is NetStat?

**NetStat** is a lightweight macOS application that lives in your menubar and provides a live visual representation of your network activity — download, upload, idle, or disconnected. It’s designed to be discreet yet informative, built natively with SwiftUI and AppKit.

---

# ✨ Key Features

- 📈 **Real-Time Network Graph**  
  Visualize your current download and upload speeds, with smooth animations and a responsive graph.

- 💤 **Idle Detection**  
  Shows subtle yellow lines when network is inactive to indicate idle state.

- 🔴 **Offline Detection**  
  Detects when you are fully offline and turns the graph red with a warning.

- 🌐 **Wi-Fi & Ethernet Aware**  
  Automatically detects your current connection type and displays its name (Wi-Fi SSID or Ethernet).

- 🌫️ **macOS native UI**  
  Elegant UI with blurred background, rounded corners and native appearance — blends right into your system.

- 📎 **No Dock Icon**  
  Launches as a menubar-only utility.

- ❌ **Quit Anytime**  
  Includes a clean “Quit NetStat ⌘Q” option in the UI.

---

# ⚙️ How to install

> [!WARNING]
> Apple GateKeeper will block the app at first launch because it’s not signed with an Apple Developer ID. This is expected for indie apps that are open-source and free.

If you're unsure, feel free to review [NetStat’s source code](https://github.com/padrewin/NetStat) — fully open, transparent, and clean.

1. Download the latest **NetStat.dmg** file from the [Releases page](https://github.com/padrewin/NetStat/releases).
2. Open the `.dmg` file and drag `NetStat.app` into your **Applications** folder.
3. Open **System Settings → Privacy & Security**, scroll down and click **"Open Anyway"** if macOS blocks it.
4. After that, launch the app again — it should now work correctly!

✅ Done! You’ll now see a small icon in your menubar and the graph when clicked.

---

# 🔁 How to update

- NetStat doesn’t yet include automatic updates, but you can always check [GitHub Releases](https://github.com/padrewin/NetStat/releases).
- Just download the new `.dmg`, replace the old version, and you're done!

> [!NOTE]
> This app is and will always be **free and open-source**. You can support its development by starring the repo or via [GitHub Sponsors](https://github.com/sponsors/padrewin).

---

# 🧪 Troubleshooting

- **Graph doesn’t move**: You may not have active traffic. Try running a speed test or downloading a file.
- **Shows 'Offline' when Wi-Fi is on**: This could be due to macOS permission limitations. Wi-Fi SSID detection may require a signed app to access full info.

---

# 👋 Thanks

If you like NetStat, consider giving it a ⭐ on GitHub, share feedback, or contribute!

> Made with ❤️ by [@padrewin](https://github.com/padrewin)

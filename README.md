# QIVARO Downloads

**QIVARO · AI 客服智能体 V1.0.4**  
The Autonomous Customer Experience Platform · 自主进化的企业客户体验智能平台

> Every Conversation. Fully Understood.

## Download for Windows

- **Installer:** [QIVARO_1.0.4_x64-setup.exe](./QIVARO_1.0.4_x64-setup.exe)
- **SHA256:** `67a650b1f6f15d18ff43e2ef8e704740f1607f3813179debe4ab2aff5dc21750`
- **Platform:** Windows 10/11 x64, WebView2 Runtime

## Update manifest

The desktop app reads [latest.json](./latest.json) from this public release channel. A newer version is downloaded in the background, SHA256-verified, and applied on the next launch. Automatic installation pauses after three consecutive failures and falls back to a manual download.

## Version notes

V1.0.4 fixes Windows toast identity: notifications now use the registered `com.douyin.aiworkbench` AUMID and display as **QIVARO** instead of Windows PowerShell. Clicking a new-message banner restores the main window and switches the workbench to the conversation tab. It also trims time text accidentally captured in conversation titles.

V1.0.3 added customer-message notifications and tray persistence, plus full configuration export/import for team reuse.

## Source and license

QIVARO is licensed under **GNU General Public License v3.0**. The source repository is private; a corresponding source copy is available to recipients on request. See [SOURCE.md](./SOURCE.md).

---

QIVARO · AI Customer Service Agent

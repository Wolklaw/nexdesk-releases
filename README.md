<h1 align="center">NexDesk</h1>

> **Spark Remote is becoming NexDesk.** The first version under the new name (0.2.0) is not published yet. Until it is, the download below is the last Spark Remote version, 0.1.7: the files are named `spark-remote-setup.exe` and `spark-remote-portable.exe`.

<p align="center">
  <b>Remote desktop for Windows, in English and French.</b><br>
  Reach your computers from anywhere, or help someone on theirs. No VPN and no open ports.
</p>

<p align="center">
  <a href="https://github.com/Wolklaw/nexdesk-releases/releases/latest"><img alt="Latest release"
     src="https://img.shields.io/github/v/release/Wolklaw/nexdesk-releases?label=release"></a>
  <a href="https://github.com/Wolklaw/nexdesk-releases/releases"><img alt="Downloads"
     src="https://img.shields.io/github/downloads/Wolklaw/nexdesk-releases/total"></a>
</p>

<p align="center">
  <a href="https://github.com/Wolklaw/nexdesk-releases/releases/latest"><b>⬇ Download for Windows</b></a> ·
  <a href="#buy-a-license"><b>Buy a business license</b></a><br>
  64-bit Windows · free for personal use · $90 CAD a year for businesses
</p>

<p align="center">
  <a href="#what-it-does">What it does</a> ·
  <a href="#install">Install</a> ·
  <a href="#using-it">Using it</a> ·
  <a href="#price">Price</a> ·
  <a href="#buy-a-license">Buy a license</a> ·
  <a href="#good-to-know">Good to know</a> ·
  <a href="#en-français">Français</a>
</p>

---

> **Preview.** This is the first public build. Try it for free on your own computers before you buy a license, and [tell me](#feedback) if something breaks.

This repository holds the Windows installer and this guide. The source code is not public.

![NexDesk, Spark look](screenshots/home-spark.png)

## What it does

- **Get help:** give your ID and session code to the person helping you. They see your screen and can use your mouse and keyboard once you accept.
- **Control another computer:** type its ID and connect. Save the computers you use often, or set a password to reach one when nobody is in front of it.
- **Transfer files** both ways, and hear the other computer's sound.
- **Encrypted from end to end:** the server that introduces the two computers can't see the session.
- **No VPN, no open ports:** both computers only make outgoing connections, and connect to each other directly when the networks allow it.
- **Two looks:** *Spark* (dark) for home and *Professional* (light) for the office. Change it any time in Settings.
- **English and French**, chosen at install time and changeable later.

![NexDesk, Professional look](screenshots/home-professional.png)

## Install

1. [Download `spark-remote-setup.exe`](https://github.com/Wolklaw/nexdesk-releases/releases/latest) from the latest release.
2. Run it. The installer is not signed yet, so Windows SmartScreen shows "Windows protected your PC". Choose **More info**, then **Run anyway**.
3. Choose English or French.
4. Choose who it is for: only you (no administrator rights needed), or everyone on the computer (asks for administrator rights).
5. Choose a look: **Spark** or **Professional**.
6. Tick **Start NexDesk when I sign in** if this computer should be reachable after a restart.
7. **Business license key:** if you already have one, paste it here. The installer checks it and tells you if it is not valid or has ended. Leave it empty for personal use, or to add it later.
8. Choose the folder and the extras, then finish with **Launch NexDesk** ticked.

Each release has a `SHA256SUMS` file. To check your download, run this in PowerShell and compare the result with the line in that file:

```powershell
Get-FileHash .\spark-remote-setup.exe -Algorithm SHA256
```

To remove it: **Settings > Apps > NexDesk > Uninstall**. The uninstaller asks whether to delete your settings too, and keeps them by default.

## Using it

**To get help:** open NexDesk and read your **ID** and **session code** to the person helping you. When they connect, NexDesk asks you first. Click **New code** to make the old code stop working.

**To control another computer:** type the ID shown on the other computer, click **Connect**, and enter its session code. Click **Add a computer** to save one in your list.

**Business license key:** open **Settings > License**, paste the key and click **Activate**. Do this on each computer people connect to. The computers you connect *from* don't need a key.

## Price

| | Who | Price |
|---|---|---|
| **Personal** | You, your family and friends, up to 5 computers, no business or paid work involved | Free |
| **Business** | Companies, public bodies, associations, any paid work, and connecting from home to a work computer | **$90 CAD a year** for 5 computers, then **$12 CAD a year** per extra computer |

Only the computers people connect *to* count. The computers you connect from are free. Taxes are extra where they apply.

A business license also adds:

- your organisation's name in the app;
- the NexDesk server as a fallback: when two computers can't connect directly (some office firewalls and proxies block it), the server carries the session. With free personal use, the two computers must be able to connect directly.

## Buy a license

Business licenses are sold on the GestionDirecte portal:

### [→ Buy a NexDesk license](https://gestiondirecte.wolklaw.dev/en/nexdesk) · [En français](https://gestiondirecte.wolklaw.dev/nexdesk)

1. Enter your company or organisation name (it is shown in the app), your email, and the number of computers (5 to 500).
2. Click **Continue to payment** and pay by card through Stripe.
3. Your key appears on the page within about a minute, and is also sent to you by email.
4. Paste it in **Settings > License** on each computer people connect to, or in the installer's key page.

**Already a GestionDirecte client?** Add NexDesk from your account page on the portal.

The license renews every year. A new key is issued at each renewal and sent by email. To change the number of computers, write to hello@wolklaw.dev.

## Good to know

- 64-bit Windows only.
- The installer is not code-signed yet, so the SmartScreen warning above is expected.
- With free personal use, a session only works when the two computers can reach each other directly. That depends on both networks; some office firewalls and proxies block it, and that is what the business license's server fallback is for.
- Installing for everyone on the computer adds an option to accept direct connections from your local network. You don't need it for normal use.
- No account is needed to use it.

## Feedback

Found a bug or have a question? [Open an issue](https://github.com/Wolklaw/nexdesk-releases/issues) or email hello@wolklaw.dev.

NexDesk was called Spark Remote until version 0.2.0. Published by Wolklaw Technologies.

---

## En français

**NexDesk** est un logiciel de bureau à distance pour Windows, en français et en anglais. Il permet de rejoindre vos ordinateurs de partout, ou d'aider quelqu'un sur le sien, sans VPN et sans ouvrir de ports.

> **Préversion.** C'est la première version publique. Essayez-la gratuitement sur vos propres ordinateurs avant d'acheter une licence, et écrivez-moi si quelque chose ne marche pas.

- **Télécharger :** prenez `spark-remote-setup.exe` dans la [dernière version](https://github.com/Wolklaw/nexdesk-releases/releases/latest). L'installateur n'est pas encore signé : Windows SmartScreen affiche « Windows a protégé votre ordinateur ». Choisissez **Informations complémentaires**, puis **Exécuter quand même**.
- **Gratuit pour un usage personnel**, sur un maximum de 5 ordinateurs.
- **Entreprises :** **90 $ CAD par année** pour 5 ordinateurs, puis **12 $ CAD par année** par ordinateur de plus. Seuls les ordinateurs auxquels on se connecte comptent. Taxes en sus s'il y a lieu.
- **Acheter une licence :** [gestiondirecte.wolklaw.dev/nexdesk](https://gestiondirecte.wolklaw.dev/nexdesk). La clé s'affiche sur la page et vous est aussi envoyée par courriel. Déjà client GestionDirecte ? Ajoutez NexDesk depuis la page de votre compte.
- **Entrer la clé :** dans l'installateur, ou plus tard dans **Paramètres > Licence**, puis **Activer**, sur chaque ordinateur auquel on se connecte.
- **Questions :** hello@wolklaw.dev

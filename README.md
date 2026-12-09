<h1 align="center">NexDesk</h1>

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
  <a href="https://github.com/Wolklaw/nexdesk-releases/releases/latest/download/nexdesk-setup.exe"><b>⬇ Download for Windows</b></a> ·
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

1. [Download `nexdesk-setup.exe`](https://github.com/Wolklaw/nexdesk-releases/releases/latest/download/nexdesk-setup.exe). To only receive help without installing anything, take [`nexdesk-portable.exe`](https://github.com/Wolklaw/nexdesk-releases/releases/latest/download/nexdesk-portable.exe) instead.
2. Run it. It is signed, but Windows SmartScreen may still show "Windows protected your PC" for a new file. If it does, choose **More info**, then **Run anyway**.
3. Choose English or French.
4. Choose who it is for: only you (no administrator rights needed), or everyone on the computer (asks for administrator rights).
5. Choose a look: **Spark** or **Professional**.
6. Tick **Start NexDesk when I sign in** if this computer should be reachable after a restart.
7. **Business license:** if you already have one, type its code here (like `ABCD-EFGH-JKMN-PQRS`). The installer checks it and tells you if it is not known or has ended. Leave it empty for personal use, or to add it later.
8. Choose the folder and the extras, then finish with **Launch NexDesk** ticked.

Each release has a `SHA256SUMS` file. To check your download, run this in PowerShell and compare the result with the line in that file:

```powershell
Get-FileHash .\nexdesk-setup.exe -Algorithm SHA256
```

To remove it: **Settings > Apps > NexDesk > Uninstall**. The uninstaller asks whether to delete your settings too, and keeps them by default.

## Using it

**To get help:** open NexDesk and read your **ID** and **session code** to the person helping you. When they connect, NexDesk asks you first. Click **New code** to make the old code stop working.

**To control another computer:** type the ID shown on the other computer, click **Connect**, and enter its session code. Click **Add a computer** to save one in your list.

**Business license:** open **Settings > License**, type your license code and click **Activate**, or click **Sign in** and there is nothing to type. Do this on each computer people connect to.

## Price

| | Who | Price |
|---|---|---|
| **Personal** | You, your family and friends, no business or paid work involved. Connect to any number of computers; with a free account, save up to 4 in your list | Free |
| **Business** | Companies, public bodies, associations, any paid work, and connecting from home to a work computer | **$90 CAD a year** with 5 saved computers, then **$12 CAD a year** per extra computer |

What counts is the number of computers saved in the list. Taxes are extra where they apply.

A business license also adds:

- your organisation's name in the app;
- the NexDesk server as a fallback: when two computers can't connect directly (some office firewalls and proxies block it), the server carries the session. With free personal use, the two computers must be able to connect directly.

## Buy a license

Business licenses are sold on the GestionDirecte portal:

### [→ Buy a NexDesk license](https://gestiondirecte.wolklaw.dev/en/nexdesk) · [En français](https://gestiondirecte.wolklaw.dev/nexdesk)

1. Enter your company or organisation name (it is shown in the app), your email, and the number of computers (5 to 500).
2. Click **Continue to payment** and pay by card through Stripe.
3. Your license code (like `ABCD-EFGH-JKMN-PQRS`) appears on the page within about a minute, and is also sent to you by email.
4. Type it in **Settings > License** on each computer people connect to, or in the installer.

**Already a GestionDirecte client?** Add NexDesk from your account page on the portal.

The license renews every year. The code stays the same: NexDesk fetches the renewed license by itself. You change the number of computers from your account on the portal.

## Good to know

- 64-bit Windows only.
- The Windows files are code-signed since 0.4.1. The publisher shown is Rock Lebrun. SmartScreen can still warn you about a file that few people have downloaded.
- With free personal use, a session only works when the two computers can reach each other directly. That depends on both networks; some office firewalls and proxies block it, and that is what the business license's server fallback is for.
- Installing for everyone on the computer adds an option to accept direct connections from your local network. You don't need it for normal use.
- No account is needed to connect. A free account lets you save computers in your list.

## Feedback

Found a bug or have a question? [Open an issue](https://github.com/Wolklaw/nexdesk-releases/issues) or email hello@wolklaw.dev.

NexDesk was called Spark Remote until version 0.2.0. Published by Wolklaw Technologies.

---

## En français

**NexDesk** est un logiciel de bureau à distance pour Windows, en français et en anglais. Il permet de rejoindre vos ordinateurs de partout, ou d'aider quelqu'un sur le sien, sans VPN et sans ouvrir de ports.

> **Préversion.** C'est la première version publique. Essayez-la gratuitement sur vos propres ordinateurs avant d'acheter une licence, et écrivez-moi si quelque chose ne marche pas.

- **Télécharger :** [`nexdesk-setup.exe`](https://github.com/Wolklaw/nexdesk-releases/releases/latest/download/nexdesk-setup.exe). L'installateur est signé, mais Windows SmartScreen peut quand même afficher « Windows a protégé votre ordinateur » pour un fichier récent. Dans ce cas, choisissez **Informations complémentaires**, puis **Exécuter quand même**.
- **Gratuit pour un usage personnel** : connectez-vous à autant d'ordinateurs que vous voulez et, avec un compte gratuit, enregistrez-en jusqu'à 4.
- **Entreprises :** **90 $ CAD par année** avec 5 ordinateurs enregistrés, puis **12 $ CAD par année** par ordinateur de plus. Taxes en sus s'il y a lieu.
- **Acheter une licence :** [gestiondirecte.wolklaw.dev/nexdesk](https://gestiondirecte.wolklaw.dev/nexdesk). Le code de licence s'affiche sur la page et vous est aussi envoyé par courriel. Déjà client GestionDirecte ? Ajoutez NexDesk depuis la page de votre compte.
- **Entrer le code :** dans l'installateur, ou plus tard dans **Paramètres > Licence**, puis **Activer**, sur chaque ordinateur auquel on se connecte.
- **Questions :** hello@wolklaw.dev

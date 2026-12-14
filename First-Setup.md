# First setup

## 1. Create your account

On the first visit Drollery asks for the **setup code** from the container log (`docker compose logs drollery`). It keeps
strangers from claiming your library before you do.

![First-run page](images/setup.jpg)

Enter the code, choose a user name and a password (at least 10 characters). This account is the **admin**. The same page
can [restore a backup](Backup-Restore-and-Updates) instead.

You land on **Settings > AI models**. AI is optional: skip it and come back later if you like.

## 2. Sign in

![Sign-in page](images/login.jpg)

After 5 wrong passwords for one name (or 30 from one address) sign-in is blocked for about 15 minutes.

## 3. Turn on two-factor sign-in (recommended)

Under **Settings > Security** press **Set up two-factor**, scan the QR code with an authenticator app (Aegis, Google
Authenticator, 1Password, Bitwarden ...) and type the 6-digit code.

![Setting up two-factor sign-in](images/two-factor-setup.jpg)

You get **backup codes**. Store them somewhere safe: each works once, for when your phone is gone. From now on signing in
has a second step, and password managers can fill the code in. A pasted or filled-in code is sent at once.

![The second sign-in step](images/two-factor-login.jpg)

## 4. Choose your language and looks

The **globe** in the header switches between English and German.

![Language menu](images/menu-language.jpg)

![The interface in German](images/german.jpg)

The **palette** button sets light, dark or automatic mode, one of three styles and the highlight colour. The choice is
kept in your browser.

![Appearance menu](images/menu-appearance.jpg)

| Playful (default) | Plain | Pixel |
|---|---|---|
| bunting, taped-up cards, a castle wall | no decoration | block-built medieval scenery |

![Dark mode](images/theme-dark.jpg)
![Plain style](images/theme-plain.jpg)
![Pixel style](images/theme-pixel.jpg)

## 5. Next steps

- [Add your first files](Adding-Content)
- [Invite others](Users-and-Roles)
- [Switch on automatic backups](Backup-Restore-and-Updates)

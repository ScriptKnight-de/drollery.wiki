# Users and roles

Everyone sees **the same library**. The role decides what they may change.

| | Admin | Editor | Viewer |
|---|:-:|:-:|:-:|
| Look, search, play, download | yes | yes | yes |
| Own password, two-factor, API keys | yes | yes | yes |
| Add, edit, delete, share items | yes | yes | no |
| Manage people, tags, duplicates | yes | yes | no |
| Users, AI, cookies, backups, server settings | yes | no | no |

## Add a user

**Settings > Users**: enter a name and password, choose the role, press **Add user**. Give them the password; they can
change it under Settings > Security.

![User management](images/settings-users.jpg)

An admin can change someone's role, set a new password (which signs them out everywhere), turn off their two-factor
sign-in if they lost their phone, or delete the account. The library is not touched when an account is deleted. You cannot
change or delete your own account there, so there is always an admin.

An API key has the rights of its owner: a viewer's key can only read.

## What a viewer sees

No upload zone, no edit forms, no share panel.

![The library as a viewer](images/viewer-library.jpg)
![An item as a viewer](images/viewer-item.jpg)

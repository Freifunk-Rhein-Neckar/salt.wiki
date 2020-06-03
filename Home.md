Welcome to the salt wiki!

# Deploy

Save all files as `salt` Group on the salt master. This allows members of that group editing inside that folder. This way no root permissions are required.

```
git config core.sharedRepository group
chmod g+s `find salt -type d`
find salt -type d -exec chmod 2770 {} \;
find salt -type f -exec chmod 0660 {} \;
```
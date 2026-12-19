# Switching from https to ssh on GitHub

1. Generate a key:

```fish
ssh-keygen -t ed25519 -C "my@email.com"
```

> [!NOTE]
> Don't create new password for this key! Skip it.

2. Copy the public key and add it at GitHub → Settings → SSH and GPG keys:

Add SSH key, the title of the key could be e.g. `HP16 laptop`.
Create separate SSH keys for all your machines.

```fish
cat ~/.ssh/id_ed25519.pub
```

> [!NOTE]
> Copy the key from the beginning (inluding the ssh-ed... key), the email address at the end is only a comment; it is not needed.

3. Test the connection:

```fish
ssh -T git@github.com
```

4. Change each repo’s remote:

```fish
git remote set-url origin git@github.com:USER/REPO.git
# example
git remote set-url origin git@github.com:tomtor8/hyprland.git
```

You can check the result with `git remote -v`.

**If you decide to remove the password created during the ssh-keygen setup**

You don’t need to generate a new key. Run:

```fish
ssh-keygen -p -f ~/.ssh/id_ed25519
```

Enter the old passphrase, then press Enter twice for an empty new one. You can use the same command later to add a passphrase back. The public key on GitHub stays the same.

Instructions: [help.github.com/.../generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)

Or put simply:

```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

**NOTE:** Be sure to edit the e-mail address

Then push enter after every prompt.

This creates `~/.ssh/id_rsa` (private key) and `~/.ssh/id_rsa.pub` (public key). You want the `.pub`.

```bash
cat ~/.ssh/id_rsa.pub
```

Copy that to the clipboard. The next step is to install the key.

Instructions: [help.github.com/.../adding-a-new-ssh-key-to-your-github-account/](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)

Or simply:

1. Click your Avatar in the top-right corner of the website
2. Click Settings
3. In the sidebar click SSH and GPG Keys

And add it by giving it a name, and pasting the public key.
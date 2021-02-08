# Overview

This page providesinstructions for configuring SSH access to repos in a private GitHub organization. After configuration, you should be able to interact with GitHub without repeatedly entering your credentials. This document summarizes content from [these GitHub help pages](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh).

# Step-by-Step (Windows)

1. Download, install and open `git bash` from [here](https://git-scm.com/downloads). 
    - Default settings are generally fine when installing, though you may want to use a text editor other than `vim`. 
    - I really like Visual Studio Code, which you can download [here](https://code.visualstudio.com/Download) and set as your text editor if desired.
    - Note that ctrl-v doesn't paste in git bash. Instead, use shift-insert or right-click and select paste.  
    - You might be able to run this from the default `cmd` prompt, but it wasn't working for me. 
3. Generate a new SSH key using the steps outlined [here](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key). To summarize:
   - Type: `ssh-keygen -t ed25519 -C "your_email@example.com"` in git bash. 
   - Use the defaults (press enter at the prompts) I did not use a passphrase. 
4. Add your ssh key to the ssh-agent using [these steps](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#adding-your-ssh-key-to-the-ssh-agent). To summarize:
    - Type: ``eval `ssh-agent -s` `` in git bash. 
    - Type: `ssh-add ~/.ssh/id_ed25519`in git bash.
5. Add the ssh key to your GitHub account using [these steps](https://docs.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account). To summarize:
    - Type:  `pbcopy < ~/.ssh/id_ed25519.pub` in git bash.
    - Paste the key in to your GitHub settings using the steps in the link above.
6. Authorize the key for use with single sign on using the instructions [here](https://docs.github.com/en/github/authenticating-to-github/authorizing-an-ssh-key-for-use-with-saml-single-sign-on). 

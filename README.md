# Pocket Signer

https://pocket-signer.github.io/

Open your own Koinos key on your own phone, check what you are about to sign, sign, then disconnect.
Nothing is kept: no server, no storage, the key lives only in the open page and is wiped on Disconnect,
when you leave, or after 5 quiet minutes.

This repository only publishes the site. The code, its tests and its rules live in
[bawcejawn/Koinos-Tools](https://github.com/bawcejawn/Koinos-Tools/tree/main/tools/pocket-signer) (MIT).
The workflow in `.github/workflows/publish.yml` rebuilds the site from that repository's `main` every 30 minutes.

# apt source for schmishape and coreshape

For Ubuntu 22.04 or later, Debian 12 or later, and others made from them, on 64-bit PCs (amd64).

**[Download schmishape](https://github.com/schmiJo/apt/releases/download/stable/schmishape.deb)**, and open the file, or:

```sh
cd ~/Downloads
sudo apt install ./schmishape.deb
```

That adds this source to your computer too, so new versions come with your other updates, or with `sudo apt update && sudo apt upgrade`.

| Package | What it is |
|---|---|
| `schmishape` | [Parametric CAD](https://github.com/schmiJo/schmishape), as a desktop app |
| `coreshape` | [The CAD kernel](https://github.com/schmiJo/OpenPartCore) as an MCP server, for Claude Code and other AI agents. The app has its own and doesn't need it |

`sudo apt install coreshape`, then for Claude Code: `claude mcp add coreshape -- coreshape-mcp --root /path/to/a/work/folder`

The app is under the AGPL-3.0, the kernel under MIT or Apache-2.0.

**This is an early version.** Known fault: hollowing a part whose round or slanted bosses or pockets overlap can leave a wall
standing inside, or one too thin, without saying so. Look at such a part in the section view.

`sudo apt remove schmishape` takes the app off again, and the source with it.

## Without the download

Adding the source by hand, which `coreshape` alone needs:

```sh
sudo curl -fsSL https://github.com/schmiJo/apt/releases/download/stable/schmishape.gpg -o /usr/share/keyrings/schmishape.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/schmishape.gpg] https://github.com/schmiJo/apt/releases/download/stable ./" | sudo tee /etc/apt/sources.list.d/schmishape.list
sudo apt update
sudo apt install schmishape coreshape
```

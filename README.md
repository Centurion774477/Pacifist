# Pacifist

I love writing software, but I always dread the moment where I have to add the script/binary to my PATH.

That's why I made Pacifist — you can add a script to your PATH with two words and get back to the important things.

```
pacifist some-local-executable
```

# Install Pacifist

To install Pacifist, you can run:
```
curl -fsSL https://raw.githubusercontent.com/Centurion774477/Pacifist/refs/heads/main/pacifist -o ~/.local/bin/pacifist && chmod +x ~/.local/bin/pacifist && echo "Done\!"
```

This script will, in essence, grab the code from GitHub (this repository), save it in a file named `pacifist`, 
make it executable, move it to your bin, and echo "Done!"

Make sure you have `curl` installed.

You'll also need `~/.local/bin` to both exist and be on your path (it probably is).
If it doesn't exist, you can run `mkdir -p ~/.local/bin`.

If it's not on your PATH, add this to your shell config file (.bashrc, .zshrc, etc.):
`export PATH=\"\$HOME/.local/bin:\$PATH\"`.

I apologize for these requirements, but know this is the end of this, as they will all disappear (for the most part) by using Pacifist.

# Pacifism

You can see a brief summary on the philosophy of Pacifism in `pacifism.txt` – I suggest you give it a look.

Despite the writing, there is nothing pacifistic about the shell script. The name developed like this:

pathy -> pathifist (play on the words path and pacifist) -> pacifist

I only chose the name Pacifist to follow the theme I set with [Nihilist](https://github.com/Centurion774477/Nihilist).

<hr>

Thanks for giving Pacifist a look.

Cheers!

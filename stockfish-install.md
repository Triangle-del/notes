# Installing Stockfish

Stockfish is a chess engine, not a chess GUI. On Linux Mint or another
apt-based distribution, install the packaged version with:

```bash
sudo apt update
sudo apt install stockfish
```

Find the installed executable:

```bash
command -v stockfish
```

If that prints nothing, check the package's installed files; on some Debian
and Ubuntu systems the engine is under `/usr/games`:

```bash
dpkg-query -L stockfish | grep '/stockfish$'
```

Verify the engine responds to the UCI protocol:

```bash
stockfish <<'EOF'
uci
isready
quit
EOF
```

The output should include `uciok` and `readyok`. If `stockfish` is not on
`PATH`, run the same commands using the full path found above.

To use Stockfish in SCID, add an analysis engine using the executable path,
enable the UCI protocol, and save the engine settings. The SCID dotfiles
snapshot keeps interface preferences but omits the machine-specific engine
path, so set that path on each installation.

The distribution package may not be the newest Stockfish release. For a
newer version, use the official downloads at
<https://stockfishchess.org/download/> and follow the installation
instructions provided with that release.

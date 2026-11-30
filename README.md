Each project gets an .envrc that exports a few variables and adds ./bin to PATH.
Secret values are read from a local file that stays out of version control.
A global direnv.toml sets a short whitelist of trusted prefixes.
After cloning a repo, run direnv allow once.
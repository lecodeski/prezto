# Prezto — Instantly Awesome Zsh

Prezto is the configuration framework for [Zsh][1]; it enriches the command line
interface environment with sane defaults, aliases, functions, auto completion,
and prompt themes.

## Fork

This fork of the original upstream repo renders my (opinionated)
customizations and adjustments in the Prezto framework to my favours as advised
upstream. This way this repo can be used also as an example, template, or simply
inspiration on how to customize the Prezto framework, how to add new modules,
etc.  
Or go ahead and simply install my variant of prezto as documented below.
Whatever floats your boat. =)

## Installation

### Manual

Prezto will work with any recent release of Zsh, but the minimum required
version is **4.3.11**.

1. Clone the repository:

    ```console
    git clone --recursive --shallow-submodules https://github.com/lecodeski/prezto.git "${ZDOTDIR:-$HOME}/.zprezto"
    ```

2. Run **one** of two setup scripts (**not as root** — they use `sudo` only
   where needed)
    1. Either run Homebrew & Prezto setup script (installs the CLI tools listed
       in `${ZDOTDIR:-$HOME}/.zprezto/setup_Brewfile`):
        ```console
        ${ZDOTDIR:-$HOME}/.zprezto/setup_homebrew_prezto.sh
        ```
    2. Or run pure Prezto setup script (requires `zsh` on `PATH`):
        ```console
        ${ZDOTDIR:-$HOME}/.zprezto/setup_prezto.zsh
        ```
        1. <details><summary><em>Optional: If Zsh is absent or you lack `sudo` (the script only sets it as login shell when both are present), manually set Zsh as your default shell on demand</em></summary>

           ```console
           chsh -s /bin/zsh
           ```

           </details>

   Both scripts back up conflicting dotfiles to `<dotfile>.bak-<timestamp>` and
   finish in a fresh login shell.

### Troubleshooting

If you are not able to find certain commands after switching to Prezto, modify
the `PATH` variable in _`${ZDOTDIR:-$HOME}/.zprofile`_ then open a new Zsh
terminal window or tab.

## Updating

`zprezto-update` (this fork's own, in _`init.zsh`_) updates the framework from
your origin, then reloads the shell via [`zprezto-restart`](#restarting) if
something was pulled. It

- stashes dirty state, fast-forwards `main`, syncs submodules, pops the stash
- rebases a checked-out feature branch onto `main` and force-pushes it
  `--force-with-lease` (only when that branch pushes to `origin` — a local-only
  or e.g. `upstream`-tracking branch is rebased but left unpushed)
- re-sources `zpreztorc` and refreshes [vendored completions][11] on every
  successful run

### Killswitch

Anything it will not resolve on its own (a non-fast-forwardable `main`, a
detached HEAD, a missing `main`/`origin/main`) it refuses and tells you to fix
manually — likewise concurrent runs from other shells or alongside a suspended
(_CTRL+Z_) one. The refusal names the recovery.

### Skipping the restart

If the reload is undesired, `-s` / `--skip-restart` suppresses it. It also makes
a failed completions refresh fatal, since a direct run can simply be repeated.

`-h` / `--help` prints the usage page.

All git handling happens isolated in a subshell. To pull manually:

```console
cd $ZPREZTODIR
git pull
git submodule sync --recursive
git submodule update --init --recursive
```

## Restarting

`zprezto-restart`, the companion to [`zprezto-update`](#updating), also works
standalone. It `exec`s a fresh zsh, keeping the login flag, the directory stack
and the Powerlevel10k command timer — so the first prompt still shows how long
the command took, shell startup included. Safer than a bare `exec zsh`: it
refuses while suspended or background jobs exist (`exec` would silently kill
them), and no-ops wherever `exec` would hit the wrong process or leave the new
shell without a terminal — a subshell, a pipeline, redirected stdin / stdout, a
non-interactive shell.

## Usage

Prezto has many features disabled by default. Read the source code and the
accompanying README files to learn about what is available.

### Modules

01. Browse [_`modules`_][9] to see what is available.
02. Load the modules you need in _`${ZDOTDIR:-$HOME}/.zpreztorc`_ and then open
    a new Zsh terminal window or tab.

### Themes

01. For a list of themes, type `prompt -l`.
02. To preview a theme, type `prompt -p name`.
03. Load the theme you like in _`${ZDOTDIR:-$HOME}/.zpreztorc`_ and then
    open a new Zsh terminal window or tab.

    ![sorin theme][2]  
    Note that the [_`git`_][10] module may be required for special symbols to
    appear, such as those on the right of the above image. Add `'git'` to the
    `pmodule` list (under `zstyle ':prezto:load' pmodule \` in your
    _`${ZDOTDIR:-$HOME}/.zpreztorc`_) to enable this module.

### External Modules

01. By default modules will be loaded from [_`/modules`_][9] and _`/contrib`_.
02. Additional module directories can be added to the
    `:prezto:load:pmodule-dirs` setting in _`${ZDOTDIR:-$HOME}/.zpreztorc`_.

    Note that module names need to be unique or they will cause an error when
    loading.

    ```sh
    zstyle ':prezto:load' pmodule-dirs $HOME/.zprezto-contrib
    ```

## Customization

The project is managed via [Git][3]. We highly recommend that you fork this
project so that you can commit your changes and push them to your fork on
[GitHub][4] to preserve them. If you do not know how to use Git, follow this
[tutorial][5] and bookmark this [reference][6].

## Resources

The [Zsh Reference Card][7] and the [zsh-lovers][8] man page are indispensable.

## License

This project is licensed under the MIT License.

[1]: https://www.zsh.org
[2]: https://i.imgur.com/nrGV6pg.png "sorin theme"
[3]: https://git-scm.com
[4]: https://github.com
[5]: https://gitimmersion.com
[6]: https://git.github.io/git-reference/
[7]: http://www.bash2zsh.com/zsh_refcard/refcard.pdf
[8]: https://grml.org/zsh/zsh-lovers.html
[9]: modules/README.md
[10]: modules/git/README.md
[11]: modules/vendored-completions/README.md

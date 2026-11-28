# Install Zsh on Git Bash in Windows (No WSL Required)

If you enjoy using **Zsh** and frameworks like **Oh My Zsh** on macOS or Linux, you don't necessarily need Windows Subsystem for Linux (WSL) to get a similar experience on Windows.

Git Bash runs on an MSYS2-derived environment, which makes it possible to experiment with adding Zsh to your Git for Windows installation.

This guide walks you through downloading Zsh, extracting its package, integrating it into Git Bash, and configuring it to launch automatically.

> **Note:** This is an unofficial installation method. MSYS2 packages are not guaranteed to be compatible with every Git for Windows release. Proceed carefully and back up your Git installation before modifying it.

## Prerequisites

Before getting started, make sure you have:

- [Git for Windows](https://git-scm.com/downloads/win) installed.
- [7-Zip](https://www.7-zip.org/) (version 21.07 or newer) or another archive extractor that supports `.zst` files.
- Administrator privileges to modify the Git installation directory.

The default Git installation directory is usually:

```text
C:\Program Files\Git
```

## Step 1: Download the Zsh Package

1. Visit the [MSYS2 Zsh Package Repository](https://packages.msys2.org/package/zsh).
2. Locate the **File** section.
3. Download the latest compatible binary package.

The downloaded file will look similar to:

```text
zsh-5.9-x-x86_64.pkg.tar.zst
```

Keep the downloaded package somewhere accessible.

## Step 2: Extract the Package

Windows does not natively support extracting `.zst` archives, so you will need an archive extraction utility.

1. Right-click the downloaded `.pkg.tar.zst` file.
2. Extract it using 7-Zip or PeaZip.
3. If the extraction produces a `.tar` file, extract that file again.

After extraction, you should see a directory structure similar to:

```text
zsh/
├── .BUILDINFO
├── .INSTALL
├── .MTREE
├── .PKGINFO
├── etc/
└── usr/
```

The `.BUILDINFO`, `.INSTALL`, `.MTREE`, and `.PKGINFO` files are package metadata. You do not need to copy them into Git for Windows.

## Step 3: Copy Zsh Files into Your Git Directory

This is where Zsh gets integrated into Git Bash.

1. Open the extracted package directory.
2. Locate the `etc` and `usr` folders.
3. Back up your existing Git installation before making changes.
4. Copy the required package files into the corresponding directories inside:

```text
C:\Program Files\Git
```

For example:

```text
Extracted Package/        Git Installation/
├── etc/             →   C:\Program Files\Git\etc\
└── usr/             →   C:\Program Files\Git\usr\
```

**Important precautions:**

- Do not blindly replace existing files or directories.
- Merge only the necessary package contents.
- Pay particular attention to existing configuration files and shared libraries.
- If Windows requests permission to modify protected files, administrator approval may be required.

The MSYS2 package may have dependencies or runtime requirements that differ from those included with Git for Windows. If Zsh fails to launch, investigate missing DLLs or compatibility issues rather than copying additional files indiscriminately.

## Step 4: Launch and Initialize Zsh

Once the files have been copied, open Git Bash.

Run:

```bash
zsh
```

If the installation is successful, Zsh should launch.

On the first launch, you may see the Zsh configuration wizard:

```text
Please choose one of the following options:

(q)  Quit and do nothing.
(0)  Exit, creating the file ~/.zshrc containing just a comment.
(1)  Continue to the main menu.
```

Press:

```text
0
```

This creates a default `.zshrc` configuration file in your home directory.

Your configuration file will typically be located at:

```text
C:\Users\<YourUsername>\.zshrc
```

You should now be inside your Zsh shell.

## Step 5: Set Zsh as Your Default Git Bash Shell

At this point, Zsh works, but you still have to type `zsh` every time you open Git Bash.

To launch Zsh automatically:

1. Navigate to your Windows user home directory.
2. Open or create the `.bashrc` file.
3. Add the following lines:

```bash
if [ -t 1 ]; then
    exec zsh
fi
```

4. Save the file.
5. Close and reopen Git Bash.

Git Bash should now launch Zsh automatically.

The `-t 1` condition checks whether standard output is connected to a terminal before executing Zsh.

To return to Bash temporarily, you can remove or comment out the configuration in `.bashrc`.

## Bonus: Customize Your Zsh Environment

Now that Zsh is running, you can start customizing your terminal experience.

### 1. Install Oh My Zsh

[Oh My Zsh](https://ohmyz.sh/) is an open-source framework for managing Zsh configurations, plugins, and themes.

Run the official installation command from your Zsh terminal:

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

Make sure `curl` and `git` are available before running the installer.

After installation, your Zsh configuration will be managed through:

```text
~/.zshrc
```

### 2. Install a Nerd Font

If you intend to use themes with icons, Powerline symbols, and additional terminal glyphs, you should install a Nerd Font.

One recommended option is:

**[MesloLGS NF](https://github.com/romkatv/powerlevel10k#fonts)**

After downloading and installing the font:

1. Open Git Bash.
2. Open the terminal appearance or font settings.
3. Select MesloLGS NF.
4. Restart the terminal.

This helps ensure that special symbols and icons render correctly.

### 3. Explore Zsh Themes and Plugins

Once Oh My Zsh is installed, you can explore different themes and plugins.

Some popular options include:

- **[Powerlevel10k](https://github.com/romkatv/powerlevel10k)** – A highly customizable Zsh theme.
- **[zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions)** – Suggests commands based on your command history.
- **[zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting)** – Highlights commands as you type.

## Important Notes and Troubleshooting

### Existing Bash Configurations

Once Zsh becomes your default shell, Bash-specific configurations in `.bashrc` will no longer be loaded in the usual way.

If you already have custom aliases, functions, or environment variables in `.bashrc`, consider migrating compatible configurations into:

```text
~/.zshrc
```

Some Bash-specific commands and syntax may need adjustments before they work in Zsh.

### Zsh Command Not Found

If Git Bash returns:

```text
bash: zsh: command not found
```

Check that:

- The Zsh executable exists in the expected Git installation directory.
- The executable is accessible through your Git Bash PATH.
- Required dependencies are available.

### Missing DLL Errors

If Zsh launches with missing DLL errors, the downloaded MSYS2 package may depend on libraries that are unavailable or incompatible with your Git for Windows environment.

Check the package dependencies and runtime compatibility before attempting to copy additional libraries.

### Restoring Git Bash

If the installation causes problems, restore the files from your backup or reinstall Git for Windows.

---

## Final Thoughts

You can experiment with bringing a Zsh-based workflow into Git Bash without installing WSL.

With Zsh, Oh My Zsh, useful plugins, and a Nerd Font, you can build a more personalized command-line experience on Windows.

**Happy Hacking!**

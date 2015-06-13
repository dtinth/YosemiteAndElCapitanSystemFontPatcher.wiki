1. Install Homebrew and XQuartz.
-------------------

Go to <http://brew.sh/>, scroll down to the __Install Homebrew__ section, copy the code and paste that into Terminal. Follow the on-screen instructions.

Also download and install [XQuartz](https://xquartz.macosforge.org/landing/).


2. Install FontForge with Python Support
----------------------------------------

In a Terminal, type in:

```bash
brew install fontforge --with-python
```

It will take a while to install FontForge, Python, and all dependencies.


3. Run the Font Patcher
-----------------------

This script should do it:

```bash
mkdir -p /tmp/YosemiteSystemFontPatcher && cd /tmp/YosemiteSystemFontPatcher && curl -L https://github.com/dtinth/YosemiteSystemFontPatcher/archive/master.tar.gz | tar xvz --strip 1 && ./bin/convenient-script && open .
```

![Hello](http://i.imgur.com/mGTQpyE.png)

### Notes on fonts to convert.

There are many variants of system fonts: Regular, Bold, Italic, Bold Italic, Medium, Medium Italic, Light, Thin, Ultra Light, and Heavy. For best results, you should convert all of them.

Otherwise, it is recommended that you convert at least these 3 fonts, as they are mostly used:

- System Font Regular
- System Font Bold
- System Font Medium P4

### First, let's convert a "Regular" font.

![Select a font file](http://i.imgur.com/JYMcRqC.png)

![Select a source font](http://i.imgur.com/NL3dIDq.png)

![Select a system font](http://i.imgur.com/bNPEGXv.png)

![Converted](http://i.imgur.com/noeP22B.png)

### Then, let's convert more fonts.

![Let's convert more fonts](http://i.imgur.com/4kQf44w.png)

![Select another source font](http://i.imgur.com/id26J5q.png)

![Select another target font](http://i.imgur.com/e0GWA4i.png)

![Converted](http://i.imgur.com/noeP22B.png)

### Repeat until all fonts are patched

![Now press cancel](http://i.imgur.com/4kQf44w.png)

![See the results](http://i.imgur.com/IEpLUfh.png)


4. Copy the Resulting Font to /Library/Fonts
------------------------------------------

![Hello Iowan Old Style](http://i.imgur.com/y4w5Aa8.png)

__Note!__ Copy to /Library/Fonts in your Macintosh HD, not your home folder. See [issue #16](https://github.com/dtinth/YosemiteSystemFontPatcher/issues/16) for more details.
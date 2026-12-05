<p align="center">
<img width=50% height=50% text-align=center alt="interactive-iceberg-logo" src="https://github.com/user-attachments/assets/0afdb4b8-3cc5-447e-9f72-776e187c5a0d" />
<p/>

There are plenty of websites and tools out there to create your own iceberg tier lists, but none of them seem to go beyond adding words to a PNG and calling it a day. So, I've spent a good few weeks [vibe] coding a *ridiculously* feature-packed tool that allows you to do so much more!

It started out with the simple idea to just add descriptions to entries, but it's grown to become a lot more as I've worked away at it.

[**Link is here, have fun!**](https://eight8100.github.io/interactive-iceberg/)

Mobile support is included, but less polished/usable than desktop - this will be worked on!

## Features

- Drag & drop entries anywhere on the iceberg, and organise by tier
- Rich descriptions, images, even YouTube embeds!
- Ability to link related entries with each other via the pickwhip tool (⊕)
- Pin favourites (★) to a dedicated panel for quick access
- You can search titles and descriptions; or find a random entry with the 🎲 icon
- Customisable tier names with image support
____
- Display controls for text size, background blur, font, tier titles, and water effect
- Lock the iceberg to prevent accidental edits while viewing
- Highlight multiple entries to move them around en masse
____
- Browser autosave plus local .zip save/load, with a restore prompt on startup
- Export your iceberg as a PNG for easy sharing

  Entry images do **not** save to the broswer's cache due to a 5MB limit (on Arc anyway), but tier images do. Entry images only save to the .zip.

<br />

<img width="3436" height="2379" alt="Release screenshot" src="https://github.com/user-attachments/assets/f68642d7-6427-46ba-94d3-4c922cbc88ed" />

<br />
<br />

[Here's an example iceberg you can try — a Galaxy on Fire 2 themed one!](https://github.com/Eight8100/interactive-iceberg/blob/main/Galaxy%20on%20Fire%20Iceberg.zip)

Just download, and then load the .zip in the Creator. Feel free to unpack the .zip and see how it all works.

**Please let me know of any bugs!**
<br />

## A note on ZIP files

Interactive Iceberg has its own lightweight .zip reader, which keeps the app small and dependency-free, so it only reads **uncompressed ("stored")** .zip files.

Any zips exported by Interactive Iceberg will load back in fine. If you unzip a project then try to zip it back up in the normal way, it won't load.You'll see a *"This ZIP uses compression this build cannot read"* message. If you do need to re-zip a project manually, use this in Terminal. Or just don't unpack the zip lol, it's not intended to be opened anyway. 

```
cd /path/to/your/project
zip -0 -r project.zip .
```

## Disclaimer

Yes, this is essentially vibe coded. However, I hate sloppily put together apps and sites, so I've made sure to get Claude to periodically read over the code and do extensive cleanups, to avoid declarations and classes being piled up and creating massive amounts of redundancies. The codebase has been through several in-depth cleanup passes to make sure there's little to no redundant code. Ideally none lol. I am not a web developer, nor do I have nearly enough time to even begin to learn half of what's included in this project. I've used AI as a tool, but certainly not a sloppy crutch. I know Github users will probably scrutinise everything about the code, but... it works and I'm happy with the state of it.

The logo was made in Photoshop by me, no generative AI used.  Thanks to [madartzgraphics](https://pixabay.com/vectors/iceberg-iceburg-ice-glacier-frozen-2070977/) on Pixabay for the iceberg icon in the logo, and whoever made the OG iceberg tier list image! I will update this if I find out who.

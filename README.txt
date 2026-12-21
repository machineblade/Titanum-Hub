TITANIUM HUB - how to use
=========================

FOLDER LAYOUT
  index.html     The website (Home, Games, Images)
  site-data.js   Auto-generated list of your games and images (don't edit)
  update.py      Scans games/ and images/ and rebuilds site-data.js
  games/         Your games
  images/        Your pictures (png, jpg, gif, webp, svg)

ADDING A GAME (automatic)
  1. Put your game in its own folder inside games/, e.g. games/my-game/
     with a main page named index.html (any other .html also works if
     there is no index.html). A single loose file like games/cool.html
     works too.
  2. Run:  python3 update.py
  3. Refresh the site. The game appears on the Games page.

  What it picks up on its own:
    Name         the <title> of the game's html (else the folder name)
    Description  <meta name="description" content="..."> in the html (optional)
    Card image   a file named thumbnail / thumb / cover / icon (png, jpg,
                 webp, svg) inside the game's folder. For a loose file
                 games/cool.html, use games/cool.png.

ADDING AN IMAGE (automatic)
  Drop the file in images/, run python3 update.py, refresh.

SUGGESTIONS BAR
  Already set to your Formspree form (xdezlvwn). The first time someone
  sends a suggestion, Formspree may email you to confirm. Click that.
  It only sends once the site is online, not from a local file.

PUTTING IT ONLINE (free)
  - Netlify: drag this whole folder onto app.netlify.com/drop
    (run update.py first so site-data.js is current).
  - GitHub Pages: upload the folder contents to a repo and enable Pages.
  Every time you add games or images, run update.py and upload again.
  Tip: on Netlify with Git, set the build command to  python3 update.py
  and it will run automatically on each deploy.

WHY THE SCRIPT?
  Websites can't list the files in a folder by themselves, so update.py
  does the scanning and writes the result for the site to read.

Orchard Spread, Six Years -- standalone copy of the web page

Upload all files to one folder on any web server and open index.html:
  index.html           the page
  replanting.mp4       film, with replanting (7.4 MB)
  no-replanting.mp4    film, without replanting (6.4 MB)
  traps-replanting.mp4     the same film with six monitoring traps (7.6 MB)
  traps-no-replanting.mp4  the same, without replanting (6.6 MB)

Keep the files together: the page finds the films by their names,
relative to itself. No server code is needed. The fonts load from Google Fonts; if that is blocked, the page falls back to system fonts.

To show only the films inside an existing page, the minimum is:
  <video src="replanting.mp4" controls muted playsinline width="1000"></video>

Simulated with the RPW-stochastic orchard model (8 m spacing, staged
collapse, temperature window for flight, temperature and humidity at
breeding, UAE climate), 26 Nov 2026; re-simulated on 12 Dec 2026 with the
parameters after the December 2026 audit (development flat from 30 to 36 C, daily
temperature noise 2.0 C, beta refitted).

Monitoring traps (28 Nov 2026): the traps only observe, so the trap films
show exactly the same simulations; index.html#traps opens the page with
the traps shown.

Farm page (farm/, 26 Nov - 3 Dec 2026): the same model drawn over an
aerial image of a date-palm farm, with or without replanting and with
five trap options in one row (no traps; four traps catching 0.5 % or
1 %; six traps catching 3 % or 10 %). Its files, sizes and history are
in farm/README.txt. Address shortcuts: farm/#traps4low, #traps4, #traps,
#traps10.

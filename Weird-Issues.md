## UVW Coordinates and Image Flipping

From: "Sharmila Goedhart" <sharmila@ska.ac.za>
Date: 8 Aug 2017 5:02 p.m.
Subject: Upside down images and katdal/fixvis
To: "Fernando Camilo" <fernando@ska.ac.za>
Cc: "Andrew Baker" <ajbaker@physics.rutgers.edu>, "Benjamin Stappers" <Ben.Stappers@manchester.ac.uk>, "Benne Holwerda" <benne.holwerda@gmail.com>, "Erwin de Blok" <blok@astron.nl>, "Ian Heywood" <ian.heywood@gmail.com>, "Mark Thompson" <m.a.thompson@herts.ac.uk>, "Matt Jarvis" <matt.jarvis@astro.ox.ac.uk>, "Matthew Bailes" <mbailes@swin.edu.au>, "Michael Kramer" <michael@mpifr-bonn.mpg.de>, "Neeraj Gupta" <nrjgupta@gmail.com>, "Paolo Serra" <pserra@oa-cagliari.inaf.it>, "Patrick Woudt" <pwoudt@ast.uct.ac.za>, "R. Srianand" <anand@iucaa.in>, "Rob Fender" <rob.fender@astro.ox.ac.uk>, "Russ Taylor" <russ@ast.uct.ac.za>, "Sarah Blyth" <sarblyth@gmail.com>

Hi all

To clarify on what needs to be done should your images be upside down. 
The latest version of katdal will correct this so that your measurement set will follow the correct conventions for CASA, wsclean and lwimager.
You can get it here: https://github.com/ska-sa/katdal
For those of you using katdal through kernsuite - this is not up to date. It is best to reinstall katdal using pip.

If you already have measurement sets that you don't want to regenerate, CASA's fixvis task (and the corresponding task in AIPS), will recalculate the uvw coordinates.  We are reasonably confident of the antenna positions in the datasets recorded after March 2017. Note that by default fixvis reuses the uvw coordinates, so set the parameter "reuse" to False.
fixvis(
    vis=msfile,
    reuse=False)

Ludwig Schwardt  also mentioned that there is potentially a more subtle error in our uvw coordinates which Tom Mauch did not have time to follow up on. Tom has up to now just recalculated the uvw coordinates the data reduction packages.  If someone could try generating an image with and without using fixvis, or compare the uvw coordinates, that would be very helpful.

Regards,
Sharmila
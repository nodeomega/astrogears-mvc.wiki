# Astrogears MVC
## Introduction
### What this is
This is primarily a personal project that I use for my hobby of studying astrology.  Given the various aspects in astrology, especially the minor aspects that haven't been studied in as great a detail (like Septiles, Biseptiles, Deciles, etc), it can be pretty easy to miss something.

I generally use this to help me look at natal (birth) chart aspects, as well as transits, synastry charts (comparing charts between two people or entities (companies, countries, etc.)), Solar Returns, etc.

This incarnation of my Astrogears web application is in MVC5, and makes extensive use of jQuery for some of its functionality.  The bootstrap CSS class setup isn't perfected yet but is on my list of things to do.

### Note:
I haven't shared the data structure yet, which is intended for use on SQL Server.  Bear with me.

### Fastest way to get your chart
Astrogears relies on a good amount of manual data entry, and does not automatically generate charts for people.  I need an ephemeris for this and a lot of calculation.  To create a chart, AstroDienst (http://www.astro.com) has an extended chart selection that one can use to generate their natal chart if interested (registration is free and free users can store up to 100 charts).  They also provide a PDF of the coordinates for each chart.  There are many other web sites where you can generate a natal chart if astro.com doesn't work for you.  However, theirs is the most robust I've found and includes a great deal of functionality.

## Included Functionality
### Asteroids
Minor asteroids in astrology, beyond Ceres/Pallas/Juno/Vesta/Chiron, is a relatively young aspect in the study of astrology.  Not everyone who studies astrology is even convinced of their validity.  That's what study is for.  Astrogears helps analyze aspects to the major bodies to asteroids.  What one makes of these aspects is up to them.  Asteroids will need to be added to the saved charts manually when using this web application.

### Arabic Parts
Arabic Parts, or Lots, are an obscure technique that is mired in calculations, and is very dependent on accurate birth or event times.  The Part (or Lot) of Fortune is the most commonly known example of these Parts/Lots.  Astrogears will automatically calculate over 300 Arabic Parts.  Whether they have validity is up for debate, however I can say that I've had personal experience with at least one transit to one of these Parts during a point in my childhood, and may not necessarily mean what you think it means.  Tread with caution when studying with these.

### Fixed Stars
Fixed Stars are what they sound like: stars fixed in the sky that some astrologers use in their study of the luminaries.  They're not really fixed, as they move in precession to the celestial equator by about 1/72nd of one degree every year.  Like the Arabic Parts and minor asteroids, there's some debate among some astrologers regarding these stars, but it does make for interesting reading and has rekindled an interest in astronomy for me, personally.  One will need to add the coordinates for a fixed star in their particular chart.
Alongside the documentation of RSP4J, we will use the ColorWave running example.
Colorwave was originally presented during a series of tutorials at ESWC, ISWC, ICWE, RW, and TheWebConf.

In the **Colorwave** running example, we observe a stream of colors (or colored
boxes). Each element is a timestamped color observation made by a
sensor.

[[/images/stream.png]]

Continuous queries can be registered on the color stream, e.g., for
counting the number of green boxes in the last 15 minutes as shown in the figure below.

[[/images/dsms2.png]]

Continuous queries over streams can be enriched with contextual domain
knowledge. For instance, for counting the *cool* colors in the last
minute window we must add an ontology of colors as shown in the figure below, 
where using an ontology we can be used for identifying **warm** colors.

[[/images/sr1.png]]
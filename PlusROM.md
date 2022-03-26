## PlusROM

The Atari2600 [Pluscart](http://pluscart.firmaplus.de/pico/) is a third-party
peripheral that gives the Atari2600 internet connectivity. Gopher2600 will
automatically determine when a `PlusROM` enabled ROM is loaded.

![plusrom cartridges ask for a username](https://github.com/JetSetIlly/Gopher2600/blob/master/.screenshots/plusrom_first_installation.png)

The very first time you load a PlusROM cartridge you will be asked for a
username. This username along with the automatically generated ID, will be used
to identify you on the PlusROM server (different ROMs can have different
servers.)

`PlusROM` cartridges can be [[rewound|Rewinding]] but cannot be rewound
backwards past a network event _boundary_. This to prevent the resending of
already sent network data.


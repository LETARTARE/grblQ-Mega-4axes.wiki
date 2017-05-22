<<<<<<< .mine
Welcome to the **GrblQ** wiki! Please feel free to modify these pages to help keep **GrblQ** up-to-date!
||||||| .r2
Welcome to the GCV wiki! Please feel free to modify these pages to help keep GrblQ up-to-date!
=======
Welcome to the GrblQ wiki! Please feel free to modify these pages to help keep '**GrblQ**' up-to-date!
>>>>>>> .r16

<<<<<<< .mine
*All texts have been translated by 'GOOGLE'*.

First of all, thanks

- **Chamnit**: the current developer of Grbl-1.1
- **ElectroKean**:  [https://github.com/electrokean/grbl/tree/6-AXIS](https://github.com/electrokean/grbl/tree/6-AXIS "Six axes") who modified Grbl for 6 axes
- **Dguerizec**:  [https://github.com/dguerizec/grbl-Mega-4axis](https://github.com/dguerizec/grbl-Mega-4axis "Fourth axis") who gave me the urge to take over an old 4-axis project using the Grbl-0.8c version

## About GrblQ 17.04 ##

**GrblQ** (Q as 'quatre' in French) and 
**17.04** (April 2017)

This project adds a fourth axis ('Q') either rotary or linear. It will be taken from ['A', 'B', 'C', 'U', 'V', 'W'], but one at a time.
Currently, my efforts have focused on rotary axes ('A', 'B', 'C').

## Configuration ##

This fourth axis uses 3 pins of the Mega2560 board

- Digital Pin **28** -> **steps** 
- Digital Pin **29** -> **direction**
- Digital Pin **13** -> **limit**

The other pins are indicated in the file 'cpu_map.h' (they are different from the Grbl version)








||||||| .r2
All texts have been translated by 'GOOGLE'.
About GrblQ 17.04
=======
**_All texts have been translated by 'GOOGLE'_**.

### About GrblQ (Quatro)

This version is based on the famous [Grbl-1.1](https://github.com/gnea/grbl) of Sonny Jeon (@chamnit) 

She is also inspired by :
- the older version [6-axis](https://github.com/electrokean/grbl/tree/6-AXIS) provided by Kean Maizels (@electrokean)
- the older version [6-axis](https://github.com/EliteEng/grbl/tree/6-AXIS) provided by Rob Brown (@EliteEng)
- more recently by the work 4-axes of Guérizec Daniel (@dguerizec) [grbl 4-axes](https://github.com/dguerizec/grbl-Mega-4axis/tree/4axis) 

She tries to manage **one** fourth axis to choose from:
- rotating (A or B or C) or
- linear (U or V or W)

### Tests

To date (May 20, 2017) the tests are incomplete on this version.

It should be noted that the linear axes have not been tested by lack of equipment!

For rotary axes, the set of tests focused on the use of commands 'G0/G1' in synchronism with the 'X/Y/Z'; use with 'G2/G3' is not supported.>>>>>>> .r16

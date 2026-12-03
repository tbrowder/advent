Santa's Checkwriter
===================

**Automating Checkwriting**

Santa's finance departmwnt continued to modernize. It was updating
the checkwriting process to satisfy new legal requirements around
the world to increase the security of financial transactions.
In doing so, the department required a method to
automate checkwriting for U.S.A. vendors,
thus the birth of the new Raku *Checkwriter* module.

NOTE: Other countries have greatly reduced check usage and to use one is very
expensive, so only Letter size check paper is provided for. If
other vendors need need other sizes they should file an issue 
at <https://github.com/tbrowder/Checkwriter>.

The first task was to design a check to be printed on the check paper stock. And
that required selection of the paper which would be Letter sized and in two
formats:

1. one check at the top of the page (for single check generation)
2. three checks on the page (for bulk check generation)

Two sources of reasonably-priced suitable check paper were found:

1. [Office Depot](https://www.officedepot.com/)
2. [Check Depot](https://checkdepot.net/)

The elves tasked with the project started with the design of
the checks in the original check book form as the starting point of
the design to be used for
the *Checkwriter* system. The existing dimensions of the
current bank-issued checks' bank routing number, the Santa 
Claus baank account number, and
check number were used for the *Checkwriter* check design.
(Note all zeroes are shown in the sample check to prevent theft.)

Fonts for the check's line of precise numerical data
were investigated for automatic reading accuracy, and
one suitable printer with magnetic ink source was selected
from <https://renewabletoner.com>

    Canon LBP122dw imageCLASS Check
    Printer with 1 RT 071 MICR Cartridge  $265.00
    free shipping
    as of 2026-11-15

At the same time, non-magnetic ink was tested with
the same font to be used for other printers 
when necessary.

The font selected was the free and open-source Nimra-Regular.otf
which is now embedded with *Checkwriter* along with a copy
of the Open Font License (OFL) and a README from the 
font creator. .

The ultimate test was to see if a vendor could 
successfully cash a check produced by *Checkwriter*
without the use of magnetic ink.

That was accomplished successfully, 
so the go/no-o test led to the other
parts of the project: making it easily usable
by other people or agencies. That is to be
done by completion and publishing of the
*Checkwriter* module. That will take a 
little more effort to ensure complete
safety of the user's private data
during installation as well as
correct information.

You can see a copy of the sample check and register
format produced for Santa Claus 
  [here](https://github.com/tbrowder.github.io/Checkwriter/resources/pdfs/SantaCheck.pdf)
 and 
  [here](https://github.com/tbrowder.github.io/Checkwriter/resources/pdfs/check-register.pdf)

 
# standard ending
Epilogue
--------

Don't forget the "reason for the season:" ✝

As I always end these jottings, in the words of Charles Dickens' Tiny Tim, "**may God bless Us, Every one!**" [2]

Footnotes
---------

1. *A Christmas Carol*, a short story by Charles Dickens (1812-1870), a well-known and popular Victorian author whose many works include *The Pickwick Papers*, *Oliver Twist*, *David Copperfield*, *Bleak House*, *Great Expectations*, and *A Tale of Two Cities*.


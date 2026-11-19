Santa's Checkwriter
===================

**Automating Checkwriting**

Another task required during Santa's finance department modernization was updating
the checkwriting process to satisfy new legal requirements around
the world to increase the security of financial transactions.
In doing so, the financial department required a method to
automate checkwriting for U.S.A. vendors (other countries
have greatly reduced check usage and to use one is very
expensive), thus the birth of the new Raku *Checkwriter* module.

The first task was to design a check to be printed on the check paper stock. And
that required selection of the paper which would be Letter sized and in two
formats:

    one check at the top of the page (for single check generation)
    three checks on the page (for bulk check generation)

Two sources of suitable paper were found:

The elves tasked with the project started with the design of
the checks in the book form as the design to be used for
the Checkwriter system. The existing dimensions of the
bank routing number, the Santa account number, and
check number were used for the Checkwriter check design.

Fonts for the check's line of precise numerical data
were investigated for automatic readind accuracy, and
one suitable magnetic ink source was selected:

At the same time, non-magnetic ink was tested with
the same font to be used for other printers used
when necessary for one-off printing (or home use).

The font selected was the free and open-source *??*
available embedded with Checkwriter.
 

# standard ending
Epilogue
--------

Don't forget the "reason for the season:" ✝

As I always end these jottings, in the words of Charles Dickens' Tiny Tim, "**may God bless Us, Every one!**" [2]

Footnotes
---------

1. *A Christmas Carol*, a short story by Charles Dickens (1812-1870), a well-known and popular Victorian author whose many works include *The Pickwick Papers*, *Oliver Twist*, *David Copperfield*, *Bleak House*, *Great Expectations*, and *A Tale of Two Cities*.


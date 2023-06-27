
## Chess2

Complete description https://en.wikipedia.org/wiki/Forsyth%E2%80%93Edwards_Notation

A FEN record contains six fields, each separated by a space. The fields are as follows:[[5]](https://en.wikipedia.org/wiki/Forsyth%E2%80%93Edwards_Notation#cite_note-5)

Piece placement data: Each [rank](https://en.wikipedia.org/wiki/Glossary_of_chess#rank) is described, starting with rank 8 and ending with rank 1, with a "/" between each one; within each rank, the contents of the squares are described in order from the a-[file](https://en.wikipedia.org/wiki/Glossary_of_chess#file) to the h-file.

 Each piece is identified by a single letter taken from the standard English names in [algebraic notation](https://en.wikipedia.org/wiki/Algebraic_notation_(chess)) (pawn = "P", knight = "N", bishop = "B", rook = "R", queen = "Q" and king = "K"). White pieces are designated using uppercase letters ("PNBRQK"), while black pieces use lowercase letters ("pnbrqk"). A set of one or more consecutive empty squares within a rank is denoted by a digit from "1" to "8", corresponding to the number of squares.

Active color: "w" means that White is to move; "b" means that Black is to move.

[Castling](https://en.wikipedia.org/wiki/Castling) availability: If neither side has the ability to castle, this field uses the character "-". Otherwise, this field contains one or more letters: "K" if White can castle kingside, "Q" if White can castle queenside, "k" if Black can castle kingside, and "q" if Black can castle queenside. A situation that temporarily prevents castling does not prevent the use of this notation.

[En passant](https://en.wikipedia.org/wiki/En_passant) target square: This is a square over which a pawn has just passed while moving two squares; it is given in algebraic notation. If there is no en passant target square, this field uses the character "-". This is recorded regardless of whether there is a pawn in position to capture en passant.[[6]](https://en.wikipedia.org/wiki/Forsyth%E2%80%93Edwards_Notation#cite_note-6) An updated version of the spec has since made it so the target square is recorded only if a legal en passant capture is possible, but the old version of the standard is the one most commonly used.[[7]](https://en.wikipedia.org/wiki/Forsyth%E2%80%93Edwards_Notation#cite_note-7)[[8]]
(https://en.wikipedia.org/wiki/Forsyth%E2%80%93Edwards_Notation#cite_note-8)

Halfmove clock: The number of halfmoves since the last capture or pawn advance, used for the [fifty-move rule](https://en.wikipedia.org/wiki/Fifty-move_rule).[[9]](https://en.wikipedia.org/wiki/Forsyth%E2%80%93Edwards_Notation#cite_note-9)

Fullmove number: The number of the full moves. It starts at 1 and is incremented after Black's move.

## Chess3

Piece placement data: Each rank is described, starting with rank 12 and ending with rank 1, with a "/" between each one; within each rank, the contents of the squares are described in order from the a and ending with h

Each piece is identified by a two letters taken from the standard English names in upper case ( (pawn = "P", knight = "N", bishop = "B", rook = "R", queen = "Q" and king = "K") plus lower case color ( w,b,r ).  A set of one or more consecutive empty squares within a rank is denoted by a double digit from "01" to "12", corresponding to the number of squares.

Starting position:

RbNbBbQbKbBbNbRb/PbPbPbPbPbPbPbPb/12/12/RwNwBwQwKwBwNwRw/PwPwPwPwPwPwPwPw/12/12/12/12/PrPrPrPrPrPrPrPr/RrNrBrQrKrBrNrRr
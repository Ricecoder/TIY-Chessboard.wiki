The array board is a representation of a chessboard. Within this array is a series of more arrays (multidimensional array). Each piece is represented by a letter (K=King, Q=Queen...etc). The uppercase letters are one team (black) and the lowercase letters represent the other (white). The board squares are represented by empty strings (' '). 
Each move is represented by using the array index positions. For example if a P moved forward two positions it's move would look like this: 
`board[4][4] = board[6][4];`
 

The first `[ ]` represents the array within the board array and the second `[ ]` represents the place within that array that the piece is. 
`board[6][4] = ' ';`
Returns the former P position back to an empty string. If a piece was in the new spot and was "captured" it would look like this:
`board[4][4] = 'P';`
```
var board = [ 
  ['R','N','B','Q','K','B','N','R'],
  ['P','P','P','P','P','P','P','P'],
  [' ',' ',' ',' ',' ',' ',' ',' '],
  [' ',' ',' ',' ',' ',' ',' ',' '],
  [' ',' ',' ',' ',' ',' ',' ',' '],
  [' ',' ',' ',' ',' ',' ',' ',' '],
  ['p','p','p','p','p','p','p','p'],
  ['r','n','b','q','k','b','n','r'] ];

console.log(board.join('\n') + '\n\n');

// Move King's Pawn forward 2
board[4][4] = board[6][4];
board[6][4] = ' ';
console.log(board.join('\n'));
Here is the output:

R,N,B,Q,K,B,N,R
P,P,P,P,P,P,P,P
 , , , , , , , 
 , , , , , , , 
 , , , , , , , 
 , , , , , , , 
p,p,p,p,p,p,p,p
r,n,b,q,k,b,n,r

R,N,B,Q,K,B,N,R
P,P,P,P,P,P,P,P
 , , , , , , , 
 , , , , , , , 
 , , , ,p, , , 
 , , , , , , , 
p,p,p,p, ,p,p,p
r,n,b,q,k,b,n,r
```

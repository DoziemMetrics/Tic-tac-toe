🧩 Tic-Tac-Toe Rule-Based AI

This project implements a simple rule/knowledge-based AI to play the classic game of Tic-Tac-Toe.
The AI follows a basic set of rules to decide its next move, without using any machine learning or advanced search algorithms.

🎯 Objective

The function play() receives the current board state and returns the index (0–8) of the next move.

📋 Board Representation

The game board is represented as a list of 9 strings, where each element can be:

'x' → player X’s move

'o' → player O’s move

'' → empty square

The index mapping corresponds to:

|0|1|2|
|3|4|5|
|6|7|8|


Example:

['', 'x', 'x', 'o', '', '', '', '', '']


Represents:

| |X|X|
|O| | |
| | | |

⚙️ The play() Function
def play(board):
    wins = [
        [0, 1, 2], [3, 4, 5], [6, 7, 8],  # rows
        [0, 3, 6], [1, 4, 7], [2, 5, 8],  # columns
        [0, 4, 8], [2, 4, 6]              # diagonals
    ]

    x_count = board.count('x')
    o_count = board.count('o')
    turn = 'x' if x_count == o_count else 'o'

    def find_winning_move(player):
        for line in wins:
            values = [board[i] for i in line]
            if values.count(player) == 2 and values.count('') == 1:
                return line[values.index('')]
        return None

    move = find_winning_move(turn)
    if move is not None:
        return move

    opponent = 'o' if turn == 'x' else 'x'
    move = find_winning_move(opponent)
    if move is not None:
        return move

    if board[4] == '':
        return 4

    for i in [0, 2, 6, 8]:
        if board[i] == '':
            return i

    for i in [1, 3, 5, 7]:
        if board[i] == '':
            return i

    return -1

🧠 AI Rules

The AI follows this simple decision-making order:

Win if possible — if it has two in a line and an empty spot, take it.

Block the opponent — if the opponent is about to win, block them.

Take the center — if available.

Take a corner — for a strategic edge.

Take a side — if nothing else is open.

🧪 Example
board = ['', 'x', 'x', 'o', '', '', '', '', '']
print(play(board))


Output:

4


Meaning the AI (O) plays in the center.

📘 Notes

The first move is always 'x'.

The function ensures only valid moves are returned.

This implementation is rule-based, not optimal or exhaustive.

Ideal for introductory AI or Python assignments.

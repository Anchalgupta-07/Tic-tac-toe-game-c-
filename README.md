# Tic-tac-toe-game-c-
My first C language project — a console-based Tic Tac Toe game for two players using basic C programming concepts.
#include <stdio.h>

char board[9] = {'1','2','3','4','5','6','7','8','9'};

void displayBoard() {
    printf("\n %c | %c | %c \n", board[0], board[1], board[2]);
    printf("---|---|---\n");
    printf(" %c | %c | %c \n", board[3], board[4], board[5]);
    printf("---|---|---\n");
    printf(" %c | %c | %c \n\n", board[6], board[7], board[8]);
}

int checkWinner() {
    int winPatterns[8][3] = {
        {0,1,2}, {3,4,5}, {6,7,8},
        {0,3,6}, {1,4,7}, {2,5,8},
        {0,4,8}, {2,4,6}
    };
    
    for(int i = 0; i < 8; i++) {
        if(board[winPatterns[i][0]] == board[winPatterns[i][1]] &&
           board[winPatterns[i][1]] == board[winPatterns[i][2]])
            return 1;
    }
    return 0;
}

int main() {
    int player = 1, choice, moveCount = 0;
    char mark;
    
    printf("Welcome to Tic Tac Toe!\n");
    
    while(1) {
        displayBoard();
        player = (moveCount % 2 == 0) ? 1 : 2;
        mark = (player == 1) ? 'X' : 'O';
        
        printf("Player %d (%c), enter position: ", player, mark);
        scanf("%d", &choice);
        
        if(choice >= 1 && choice <= 9 && 
           board[choice-1] != 'X' && board[choice-1] != 'O') {
            board[choice-1] = mark;
            moveCount++;
            
            if(checkWinner()) {
                displayBoard();
                printf("Player %d wins!\n", player);
                break;
            }
            else if(moveCount == 9) {
                displayBoard();
                printf("It's a draw!\n");
                break;
            }
        }
        else {
            printf("Invalid move! Try again.\n");
        }
    }
    
    return 0;

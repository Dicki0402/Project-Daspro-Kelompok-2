#include<stdio.h>
#include<stdlib.h>
#include<conio.h>
#include<windows.h>
#include<time.h>

#define WIDTH 20
#define HEIGHT 20

int x, y, foodX, foodY, score;
int tailX[100], tailY[100];
int nTail;
int dir;
int lastDir;
int speed;

void hideCursor() {
    HANDLE consoleHandle = GetStdHandle(std

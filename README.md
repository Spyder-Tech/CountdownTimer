# Java Countdown Timer

A simple Java program that implements a countdown timer. The program prompts the user to enter the number of seconds to count down from, then displays the countdown in the console, updating every second. When the countdown reaches zero, it displays a celebratory message.

## Features

- User input for countdown duration
- Real-time countdown display
- Customizable countdown time
- Celebratory message upon completion

## Usage

1. Compile the Java program:
    javac Main.java

Run the compiled program:

    java Main

When prompted, enter the number of seconds you want to countdown from, then press Enter.

Example:

Enter # of seconds to countdown from: 10

10
9
8
7
6
5
4
3
2
1
0
Happy New Year!


## How it works
The program uses Java's Timer and TimerTask classes to schedule a task that runs every second. It decrements the countdown counter and prints the remaining seconds until it reaches zero, at which point it cancels the timer and displays a message.

## License
This project is for educational purposes. Feel free to modify and use it as needed.

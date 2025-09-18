CC = g++
CFLAGS = -c -Wall

all: my_program

my_program: main.o isOdd.o
	$(CC) -o my_program main.o isOdd.o 

main.o: main.c 
	$(CC) $(CFLAGS) main.c 

isOdd.o: isOdd.c 
	$(CC) $(CFLAGS) isOdd.c 

# .PHONY: clean
clean:
	rm -f my_program *.o 
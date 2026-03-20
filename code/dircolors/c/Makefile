CFLAGS=-I./include -g
SRCS := $(wildcard *.c)
OBJS := $(SRCS:.c=.o)
LDFLAGS= -lcrypto -lssl -lgmp -lselinux -lacl

.PHONY: all
all: clean dircolors

dircolors: $(OBJS)
	gcc $^ $(LDFLAGS) -o $@

%.o: %.c
	gcc $(CFLAGS) -c $< -o $@

.PHONY: clean
clean:
	rm -rf $(OBJS) dircolors

CXX = g++
CXXFLAGS = -Wall -Wextra -std=c++11 -I.

EXEC_TARGET = my_app
LIB_TARGET = libcalculator.a

LIB_OBJS = calculator.o
EXEC_OBJS = main.o

all: $(EXEC_TARGET)

$(EXEC_TARGET): $(EXEC_OBJS) $(LIB_TARGET)
	$(CXX) $(CXXFLAGS) $(EXEC_OBJS) -L. -lcalculator -o $(EXEC_TARGET)

$(LIB_TARGET): $(LIB_OBJS)
	ar rcs $@ $^

%.o: %.cpp
	$(CXX) $(CXXFLAGS) -c $< -o $@

clean:
	rm -f $(EXEC_TARGET) $(LIB_TARGET) $(LIB_OBJS) $(EXEC_OBJS)

.PHONY: all clean

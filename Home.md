# BENCH Variable
This is a unsigned long variable that must be defined before measuring.

# CLOCKS Function
The clocks function measures the clock cycles of a specified function.
Measuring is taken right before and after the function is called.
    CLOCKS(RANDOM,FUNCTION)
FUNCTION is called BENCH*BENCH times, every BENCH times the RANDOM function is called.
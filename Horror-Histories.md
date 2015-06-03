* Global variables was getting messed up and scheduler wasn't working as expected. The reason was IRQ stack overflow. I didn't reset the SP.

* Was calling schedule() before clearing the timer interrupt, so timer was going crazy.
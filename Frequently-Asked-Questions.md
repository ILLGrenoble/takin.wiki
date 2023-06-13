[Back to Contents](Home).

## Frequently Asked Questions
- Why does the resolution convolution [simulation](Resolution-Convolution) or [fitting](Convolution-Fitting) not start?  
  This might be due to a configuration error or -- in the case of [*Python* S(Q, E) models](Python-S(Q,-E)-Models) -- a syntax error in the *Python* script file. As the convolution tool delegates the actual work to sub-processes, it does not directly show errors from these processes. Instead any errors can be found in the log file (in *Takin's* main window select "Help" -> "Log..." from the menu) or on the console if *Takin* is launched from the command line.

# λTime
## Pitch
Because typical scheduling apps have very limited notions of repetition, scheduling assignments and other tasks that repeat frequently takes a lot of manual effort. λTime reduces that effort by replacing clunky scheduling UIs with a full-on Turing-complete event configuration language.

## Features
The programming language's semantics will probably be oriented around core Event/EventSet/etc types that the engine can access to display to the user. 
## Possible Architectures
We'll have a separate module defining the language and its semantics. Events will have some sort of graph representation internally, and EventSets will be limited enough that it's relatively fast to find and update them as necessary.

## People
Andrew Slade
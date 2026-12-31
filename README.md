# Flight Routes Graph

Course project for the Data Structures II class, BSc in Computer Science, IFMG (2022). Written in plain Java, with no external libraries.

## What it does

Loads a data set of US airports, routes and flights and answers questions through a console menu:

- Shortest path between two airports, using Dijkstra's algorithm with an indirect binary heap
- Direct flights that leave a given airport
- Airport, route and flight listings

Two graphs share the same airports: an undirected graph for routes and a directed graph for flights. Both use adjacency lists.

**Known limits:** distances are rounded down to whole kilometers per route. The Hamiltonian circuit option is only a simplified degree check, not a full search.

## Run

```
javac -encoding UTF-8 -d out Main.java
java -cp out Main
```

Run it from the project folder, so it finds `Voos_Original.txt`. The menu and the code comments are in Portuguese.

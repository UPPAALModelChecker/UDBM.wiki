# UPPAAL DBM Library

<acronym title="Difference Bound Matrix">DBM</acronym>s [dill89, rokicki93, lpw:fct95, bengtsson02] are efficient data structures to represent clock constraints in timed automata [ad90]. They are used in UPPAAL [lpy97, [by04](materials/by04-bookchapter.pdf), bdl04] as the core data structure to represent time. The library features all the common operations such as up (delay, or future), down (past), general updates, different extrapolation functions, etc.. on DBMs and federations. The library also supports subtractions. The API is in C and C++. The C++ part uses active clocks and hides (to some extent) memory management.

  * Reliable <br/>
    The DBM library has an extensive test suite with an extra alternative implementation of the algorithms. This implementation has also been tested on countless case studies.
  * Performant <br/>
    The DBM library is the fruit of many years of development of UPPAAL, bringing to the mainstream efficient algorithms to manipulate DBMs. The API is available in C and C++.
  * Current <br/>
    The DBM library is based on the latest internal development version of UPPAAL, containing the latest performance and language improvements.

### Download
  * [UDBM on Github](https://github.com/UPPAALModelChecker/UDBM)
  * [Download version 2.0.8](https://www.it.uu.se/research/group/darts/uppaal/download/registration.php?id=3&subid=0)

  * [Work-in-progress manual](http://people.cs.aau.dk/~adavid/UDBM/manual-061023.pdf) (Last updated 2006-10-23)

### References

*   [dill89] David L. Dill. _Timing Assumptions and Verification of Finite-State Concurrent Systems._ LNCS 407\. Springer Berlin 1989, pp 197-212.
*   [rokicki93] Tomas Gerhard Rokicki. _Representing and Modeling Digital Circuits._ Ph.D. thesis, Standford University 1993.
*   [lpw:fct95] Kim G. Larsen, Paul Pettersson, and Wang Yi. _Model-Checking for Real-Time Systems._ Fundamentals of Computation Theory 1995, LNCS 965 pages 62-88.
*   [bengtsson02] Johan Bengtsson. _Clocks, DBM, and States in Timed Systems._ Ph.D. thesis, Uppsala University 2002.
*   [ad90] Rajeev Alur and David L. Dill. _Automata for Modeling Real-Time Systems._ International Colloquium on Algorithms, Languages, and Programming 1990, LNCS 443 pages 322-335.
*   [lpy97] Kim G. Larsen, Paul Pettersson, and Wang Yi. _UPPAAL in a Nutshell._ International Journal on Software Tools for Technology Transfer , October 1997, number 1-2 pages 134-152.
*   [[by04]](materials/by04-bookchapter.pdf) Johan Bengtsson and Wang Yi. _Timed Automata: Semantics, Algorithms and Tools._ Concurrency and Petri Nets 2004, LNCS 3098.
*   [bdl04] Gerd Behrmann, Alexandre David, and Kim G. Larsen. _A Tutorial on UPPAAL._ 4th International School on Formal Methods for the Design of Computer, Communication, and Software Systems (SFM-RT'04), LNCS 3185.
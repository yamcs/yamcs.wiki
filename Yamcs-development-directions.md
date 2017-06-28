### Main development directions

1. Integration with CSS BOY for basic monitoring and commanding (and removal of dependencies of non open-source tools such as USS and MCSTools). 
  - <del>integration basic TM</del> (done)
  - <del>integration for TC</del> (done)
  - <del>integration for replays</del>(done)
  - <del>integration for events</del>(done)
This is now called Yamcs Studio.

4. Trend analysis, failure detection and all kind of goodies.

5. Make a package for "low cost ground station", so Yamcs together with antenna and TX/RX equipment.

6. Improve commanding capabilities in the direction of EGS-CC (which is itself derived from ECSS-E-ST-70). They have something generic called "activity" which can be a command but also a script. Maybe also related to MobiPV somehow.

7. Some sort of Audio Video integration -> this is what some people want but I (Nicolae) think should be out of Yamcs. Still some support from Yamcs for synchronized replays may be useful.

9. Add support for one traditional MySQL database (to be verified that it can meet the performance).

10. Add support for a "big data" database such as HBase.

11. XTCE Definition:
 - Improve array support (I think that's a separate concept than repeats in XTCE)
 - Use a custom parser for interpreting arbitrarily nested conditions throughout the spreadsheet XTCE definition
 - Context-specific calibrators (not sure how useful, is included in the new PUS standard).

#### Misc:
- improve that yamcs-web USS clone and make it work also for OPIs
- make the manual beginner-friendly
- on another note, I'm often bugged that I have to open each client separately. Maybe there's some things that can be done there, without losing any of the current flexibility.

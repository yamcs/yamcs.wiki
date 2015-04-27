### Main development directions

1. Integration with CSS BOY for basic monitoring and commanding (and removal of dependencies of non open-source tools such as USS and MCSTools)
  - <del>integration basic TM</del> (done)
  - <del>integration for TC</del> (done)
  - integration for replays
  - integration for events

2. Integration with  [SPELL](https://code.google.com/p/spell-sat/) for procedure execution/monitoring.

3. Archive improvements especially related to post-processing function. Trend analysis, failure detection and all kind of goodies.

4. <del>Finalize and make official the REST interface for retrieving data from archive.</del> (done)

5. Make a package for "low cost ground station", so Yamcs together with antenna and TX/RX equipment.

6. Improve commanding capabilities in the direction of EGS-CC (which is itself derived from ECSS-E-ST-70 I think). They have something generic called "activity" which can be a command but also a script. Maybe also related to MobiPV somehow.

7. Some sort of Audio Video integration -> this is what some people want but I (Nicolae) think should be out of Yamcs. Still some support from Yamcs for synchronized replays may be useful.

8. <del>Replace TokyoCabinets with RocksDB </del> - done

9. Add support for one traditional MySQL database (to be verified that it can meet the performance).
 
10. Add support for a "big data" database such as HBase.

11. XTCE  Definition:
 - Improve array support (I think that's a separate concept than repeats in XTCE)
 - Use a custom parser for interpreting arbitrarily nested conditions throughout the spreadsheet XTCE definition
 - Context-specific calibrators (not sure how useful, is included in the new PUS standard).

### More stuff from Fabian

- <del>JDK 8</del> done


#### PacketViewer:
- A feature where you can transpose any parameter of your choice to a column in the packet list. Wireshark has similar functionality. Would require refactoring the way the packet list is created now.
- PacketViewer should be able to open packets with any spreadsheet definition whatsoever (currently it only opens packets with a limited set of headers). I guess some parameters will need to be flagged such that they feature in the packet list.

#### Misc:
- some GUI for navigating the XTCEDB would be a nice-to-have.
- improve that yamcs-web USS clone and make it work also for OPIs
- make the manual beginner-friendly
- on another note, I'm often bugged that I have to open each client separately. Maybe there's some things that can be done there, without loosing any of the current flexibility.

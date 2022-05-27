In order to support the FFRD pilots gridded data needs to be provided to HEC-HMS as well as a time window for the time when that event should take place.  Currently HEC-WAT does not have a plugin to provide gridded precipitation data to plugins in the program order. To do this a plugin in HEC-WAT 1.1 needs to be developed that implements the EventGenerator interface. This gives the ability to set the time window for each event in the compute sequence as well as provide input data locations that point to the resources consumed by the downstream plugin in the program order.

In order to reduce the file I/O the plugin needs to point to the precipitation events in a consistent data location (like the root directory of the WAT project) with a fixed path provided to the HMS plugin when it runs each event. Since Events in WAT are sequential for local computes this should not cause any problems locally. For Distributed computes each compute run in parallel is done in a separate VM so there will also be no problem for this strategy there either.

The plugin will store user preferences in an xml file including:

* Event Start Date Distribution in days from the first day of the year
   * triangular
   * uniform
   * empirical
   * 4 parameter beta
* user defined dss file containing grid sets
* Alternative name
* output data locations
The plugin will perform the following workflow:

sample start dates for the number of years in the Simulation RunTimeWindow
select events for each start dates
Set end dates for runtime windows for each event based on the grid set selected
develop an array of RunTimeWindows to pass to WAT to define the event start

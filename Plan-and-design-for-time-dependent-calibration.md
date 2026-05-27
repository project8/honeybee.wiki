So use case(more detail) and features::
- Querying some gauge over time and the backend should handle the changing calibration
- Validity of calibration, making sure one is able to compare two calibration methods for one thing 
      - So this might be simple vs detail (old vs new) calibrations
      - Have two different results from two valid calibration, and being able to compare them 
- Periodic calibration to convert sensor outputs that constantly change into something physicists can use  
- Handle time dependent setup table for one device(like a gauge being connected to a different chamber than before) 
      - If data is requested for some period, then if there is change to the state of system within that time, honeybee should be able to handle sort of contextualized information, and present that to the users
      - Currently: user can query for anything in the chain of connection, so for a specific sensor or a chamber. In this case, the readout for some arbitrary chamber `I` maybe return nothing if the sensor that was mapped to that chamber is moved already
- whenever you update the setup, then the configuration of the setup would change, and other part of a overflow need to understand that
      - if its(Honeybee) primary: then if need to have a way to visually present the change so that other sub-system of the workflow can use that(visualization and exporting)
      - if its secondary: have a way to easily integration it by importing 
- Make sure we are able to know about unit changes for specific device(like a pirani readout being updated from torr to mBar)
- Be able to handle name changes of specific part of the setup(like ATDS to something else)
     - or something smaller like the naming for the gas system
- handle changes in the DB, being adaptive in the transition from from SQL DB to something else(easy transition, minimize incompatibility)
- changes in the DB table we are reading from(for different phases)


Possible solutions: 
- Json parsing, Sql, css, excel 
- Several ktf files(switch and handle them via some standardized name, date, and database of the file name)
- Having conditional branching using the ktf file(Honeybee partially already does this)
- Visualizing time dependent metadata: Json, HTML, Mermaid, Slow dash, exporting excel 
- possible look up on modern approaches to graph DB g




Idea for data structure: 


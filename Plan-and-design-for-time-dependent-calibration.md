So use case(more detail):
- Querying some gauge over time and the backend should handle the changing calibration
- Validity of calibration, making sure one is able to compare two calibration methods for one thing 
      - So this might be simple vs detail(old vs new) calibrations
      - Have two different results from two valid calibration, and being able to compare them 
- Periodic calibration to convert sensor outputs that constantly change into something physicists can use  
- Handle time dependent setup table for one device(like a gauge being connected to a different chamber than before) 
      - If data is requested for some period, then if there is change to the state of system within that time, honeybee should be able to handle sort of contextualized information, and present that to the users

- Make sure we are able to know about unit changes for specific device(like a pirani readout being updated from torr to mBar)
- Be able to handle name changes of specific part of the setup(like ATDS to something else)
     - or something smaller like the naming for the gas system
- handle changes in the DB, bring adaptive in a transition from from SQL DB to something else(easy transition, minimize incompatibility)
- changes in the DB table we are reading from(for different phases)



Features: 


Possible solutions: 



Idea for data structure: 


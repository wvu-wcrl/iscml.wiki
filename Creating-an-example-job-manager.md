## Introduction

This example demonstrates the process for creating a new PCS job manager.
A reader who has completed this example is prepared to begin adding their own job managers to PCS
and explore more advanced job manager functionality.

It is assumed that the reader
  1. has been granted access to the PCS account stored on the WCRL cluster. 
      To test this, execute

     `> ssh pcs@wcrl.csee.wvu.edu`
     
     If you do not have access, contact the administrator.


  2. possesses fundamental knowledge of MATLAB and Linux command line usage.




## Creating the Example Job Manager

In this example we will create a simple job manager which sums real numbers until a threshold is reached.
Specifically, PCS tasks are executed which return the number "1", and these numbers are summed
by the job manager up to the value "20".  This minimal job manager demonstrates all of
the concepts necessary to create more sophisticated job managers.


1. Log in to the WCRL cluster via SSH using PCS credentials

    `> ssh pcs@wcrl.csee.wvu.edu`


2. Switch to the directory containing PCS job managers

    `> cd jm/`


3. Copy the job manager skeleton directory.  The new directory will contain the new job manager.
  
    ` > cp -r skel/ example/`

   The job manager skeleton directory contains the code framework used to implement all job managers.


4. Switch to the newly created job manager directory and perform a directory listing

    ` > cd example/`

    ` > ls -l`

      The directory contents are 

        cfg       Configuration files for the job manager and users.
        log       Job manager logging information.
        src       Implementation scripts for the job manager.
        Temp      Temporary processing directory for data files.
        Usage     Storage location for job manager state.


5. Switch to the implementation scripts directory and perform a directory listing

     ` > cd src/ `
     ` > ls -l `
        
        @SpecificJobManager/       Contains class definition for job manager.
        StartJM.m                  MATLAB script to start the job manager.

       
6. Switch to the class definition directory

    
       

    
    

   
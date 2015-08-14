## Introduction

This example demonstrates the process for creating a new PCS job manager.
A reader who has completed this example is prepared to add their own job managers to PCS.

In this example we will create a simple job manager which sums real numbers until a threshold is reached.
Specifically, PCS tasks are executed which return the number "1", and these numbers are summed
by the job manager up to the value "20".  This minimal job manager demonstrates all of
the concepts necessary to create more sophisticated job managers.

It is assumed that the reader
  1. has been granted access to the PCS account stored on the WCRL cluster. 
      To test this, execute

     > ssh pcs@wcrl.csee.wvu.edu
     
     If you do not have access, contact the administrator.


  2. Possesses fundamental knowledge of MATLAB and Linux command line usage.


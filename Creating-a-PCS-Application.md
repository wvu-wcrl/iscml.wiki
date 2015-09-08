The goal of this guide is to describe the process for creating a PCS application.
A PCS application is defined as a job manager and worker task which are executed together
to perform a desired computation, along with the supporting software infrastructure.


This document is a draft. 

    Draft descriptions

    Draft 1, 9/7, Outline steps for creating PCS application, describe flow of data structures


Osiris is a open-source library for performing iris recognition.  In this example, we apply Osiris
to compute a matching score between two images submitted to the IrisCloud PCS application.

The name of the example application is _IrisCloud_.

# Create the Worker Task
  The worker task executes Osiris to produce a matching score given two input images and a set of Osiris parameters.  



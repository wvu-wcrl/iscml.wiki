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

The work task implementation is created under PCS path

    projects/IrisCloud/algorithms/


The entry function for the worker is defined in script

    projects/IrisCloud/algorithms/osiris/IrisCloud.m

The project configuration file for a user contains the following parameters
which configure the path to the entry function

    FunctionName = IrisCloud
    FunctionPath = /rhome/pcs/projects/IrisCloud/algorithms/osiris


The entry function selects the specific matching algorithm to execute as specified
by the task input parameters.

The input to IrisCloud is the data structure

    InputParam

a MATLAB structure containing the following variables

    InputParam.AlgorithmParams                 Parameters specific to the chosen algorithm
              .AlgorithmParams.AlgorithmType   {osiris, HOG}.  The algorithm type. Determines
                                                               specific algorithm code to execute.
               
 The script which executes Osiris is
   projects/IrisCloud/Algorithms/osiris/Matching.m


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

The input to IrisCloud worker is the data structure

    InputParam

a MATLAB structure containing the following variables

    InputParam.AlgorithmParams                 Parameters specific to the chosen algorithm
              .AlgorithmParams.AlgorithmType   {osiris, HOG}.  The algorithm type. Determines
                                                               specific algorithm code to execute.
               
 The script which executes Osiris is
   projects/IrisCloud/Algorithms/osiris/Matching.m





# Create the IrisCloud Job Manager

  Following the instructions in the tutorial [Creating an example job manager](https://github.com/wvu-wcrl/iscml/wiki/Creating-an-example-job-manager), create the IrisCloud job manager.

The IrisCloud job manager implementation is contained at PCS path
   jm/IrisCloud

The JobParam data structure read from the user has contents

    JobParam.UserType         {EndUser, Developer}  
    JobParam.ImageOnePath     Filesystem path to first image submitted by user.
    JobParam.ImageTwoPath     Filesystem path to second image submitted by user.

Job pre-processing adds a structure to JobParam containing algorithm parameters as

    JobParam.AlgorithmParams  Matching algorithm parameters.

The job state structure read from the user contains a variable which stores
  the matching score
    
    JobState.MatchingScore = -9.99

  The value -9.99 is used by the job manager to determine whether to stop the job.  Once a task
  returns a computed matching score, it will take a value between 0 and 1.  When the value changes,
  the job manager halts the job.



  The task input parameter structure is 
   
     InputParam

  The job manager creates InputParam and loads it with the following values
    
      InputParam.ImageOnePath         Filesystem path to first image submitted by user.
      InputParam.ImageTwoPath                     "      second "
      InputParam.AlgorithmParams      Matching algorithm parameters.
      InputParam.UserType             {EndUser, Developer}
      InputParam.JobState             Structure containing matching score.


The task executes and computes a matching score using the selected matching algorithm.

The matching is added to the JobState structure and returned to the user's job output queue.


The user job manager configuration file specifies the following path to
the worker code and user's job queue path

    CodeRoot = /home/pcs/projects/IrisCloud
    JobQueueRoot = <user_lhome>/Projects/IrisCloud



# Unit Tests

This section describes unit tests for the PCS IrisCloud application.


## Matching using Osiris Algorithm

This unit test describes a process for verifying that the IrisCloud job manager and worker are
properly deployed to compute matching scores using the Osiris library.

UN

1. Log in to the cluster as the PCS user.

    `> ssh pcs@wcrl.csee.wvu.edu`

2. Enroll the testing user account as a member of the IrisCloud project.
 
    `> sudo ~/acctm/proj/cr_proj_dir /home/UN UN IrisCloud`

   where UN is your cluster username.

3. Start the IrisCloud job manager. Specify the short queue.

    `> sudo pcs short start IrisCloud`

4. Log in to the cluster using your username.

    `> ssh UN@wcrl.csee.wvu.edu`

5. Copy test images to your IrisCloud data directory.

    `> cp /home/pcs/jm/IrisCloud/tst/*.tiff Projects/IrisCloud/Data/`

6. Create the test job file and copy to your IrisCloud job input directory.

    `> matlab`

    `>> JobParam.ImageOnePath = '/rhome/UN/Projects/IrisCloud/Data/image1.tiff'`
    `>> JobParam.ImageTwoPath = '/rhome/UN/Projects/IrisCloud/Data/image2.tiff'`
    `>> JobParam.UserType = 'EndUser'`

    `>> JobState.MatchingScore = '-9.99'`

    `>> save('test_iriscloud.mat', 'JobParam', 'JobState')`
    `>> exit`

    `> cp test_iriscloud.mat ~/Projects/IrisCloud/JobIn`

7. Load completed job file and observe output

    `> matlab`

    `>> load ~/Projects/IrisCloud/JobOut/test_iriscloud.mat`

    `>> JobState.MatchingScore`

       MatchingScore should contain a value ~0.47. 
 
       If MatchingScore is not close to this value or JobState does not exist, check
       variable JobInfo for debugging information.
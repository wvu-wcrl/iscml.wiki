## Introduction

This example demonstrates the process for creating a new PCS job manager.
A reader who has completed this example is prepared to begin adding their own job managers to PCS
and explore more advanced job manager functionality.

It is assumed that the reader
  
  1. has an account on the WCRL cluster.

  2. has been granted access to the PCS account stored on the WCRL cluster. 
      To test this, execute

     `> ssh pcs@wcrl.csee.wvu.edu`
     
     If you do not have access, contact the administrator.


  3. possesses fundamental knowledge of MATLAB and Linux command line usage.

 
Follow the instructions in the following sections in order to create an example job manager!


## Implementing the Job Manager Class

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

      `> cd src/`
 
      `> ls -l` 
        
        @SpecificJobManager/       Contains class definition for job manager.
        StartJM.m                  MATLAB script to start the job manager.

       
6. Switch to the class definition directory and perform a directory listing

    ` > cd @SpecificJobManager`

     Note that our present working directory is

      `/rhome/pcs/jm/example/src/@SpecificJobManager`

    ` > ls -l `
    
     The methods in this directory implement the job manager.  Each are required
     and have a defined purpose.

           CalcTaskInputParam.m       Calculates parameters passed to each task.
           DetermineStopFlag.m        Determines when to stop the job.
           PreProcessJob.m            Job parameter and state pre-processing (optional).
           SpecificJobManager.m       Job manager constructor.
           UpdateJobState.m           Updates job state using task results.

    
    
7. Implement method which calculates task input parameters.

      In this example, the input to each task is an exact copy of the
       job parameter structure, with no transformations performed on the
       structure.

       Edit *CalcTaskInputParam.m* and enter the following code

          function TaskInputParam = CalcTaskInputParam(obj, JobParam, JobState, NumNewTasks)
            % In this example, TaskInputParam is identical to JobParam.
            TaskInputParam = JobParam;
          end


     
8. Implement method which determines job stopping criteria.

      In this example, the job stops when a real-valued variable
      which accumulates numbers from the tasks reaches a value
      greater than 20.

       Edit *DetermineStopFlag.m* and enter the following code

         function [StopFlag, JobInfo, varargout] = ...
          DetermineStopFlag(obj, JobParam, JobState, JobInfo, JobName, Username, FiguresDir)

            if JobState.u_s > 20,
              StopFlag = 1;
            else 
              StopFlag = 0;
            end

            varargout{1} = JobParam;
            varargout{2}= JobState;

          end

         

9. Implement method which performs job pre-processing.

      No pre-processing is necessary in this example.
      The method passes inputs directly to outputs.

       Edit *PreProcessJob.m* and enter the following code

        function [JobParam, JobState, JobInfo, PPSuccessFlag, PPErrorMsg] =...
            PreProcessJob(obj, JobParamIn, JobStateIn, JobInfoIn, CurrentUser, JobName)

           JobParam = JobParamIn;
           JobState = JobStateIn;
           JobInfo = JobInfoIn;

           PPSuccessFlag = 1;

           PPErrorMsg='';
         end


10. Implement method which updates job state.

      The job state is updating by accumulating the numbers computed by
      the tasks.

      Edit *UpdateJobState.m* and enter the following code

         function JobState = UpdateJobState(obj, JobStateIn, TaskState, JobParam)

           JobState.u_s = JobStateIn.u_s + TaskState.u;

         end


## Preparing the Job Manager and User Configuration Files

Job manager behavior is configured by specifying parameters in its configuration file.
In addition, users require job-manager specific configuration files to communicate
information to the job manager regarding the location of their jobs.

In these steps we prepare the job manager and user configuration files.


1. Switch to the job manager configuration directory and perform a directory listing.

   ` > cd ~/jm/example/cfg `

   ` > ls -l `

           skel_cfg      Template for user configuration file.
           skel_JM_cfg   Job manager configuration file template.


2. Rename the template job manager and user configuration files to contain the name of the example project.
  
    ` > mv skel_JM_cfg example_JM_cfg`

    ` > mv skel_cfg example_cfg`
     

3. Open the job manager configuration file in a text editor and set the following variable values.
   
    ` > emacs -nw example_JM_cfg `

        ProjectName = example
        TempJMDir = /home/pcs/jm/example/Temp
        JMInfoFullPath = /home/pcs/jm/example/Usage/example_jmUsageInfo.mat
        UserCfgFilename = example_cfg



4. Open the user configuration file in a text editor and set the following variable values.
   
    ` > emacs -nw example_cfg `

        CodeRoot = /home/pcs/projects/example
        FunctionName = exampleWorker
        FunctionPath = /rhome/pcs/projects/example


## Add the job manager to the PCS startup scripts

These steps describes the process to add the example job manager to the PCS
startup scripts so that the job manager can be started quickly.

1. Switch to the PCS supporting scripts directory

   ` > cd ~/tc/supp `

2. Add the example job manager to the startup scripts

   Edit the file *jms* in a text editor and add the following

         # example job manager                                                                                                                
         jm_example(){
         QCfg=$1

         PATH_JM=/home/pcs/jm/example/src                  # path to BEC JM startup script                                                    
         JM_CFG=/home/pcs/jm/example/cfg/example_JM_cfg   # path to configuration file                                                        

         screen -S example_$Q -m -d matlab -r "cd $PATH_JM; StartJM('$JM_CFG','$QCfg')"
         }


3. Start the job manager by executing the following

   ` > pcs short start example `



## Create the Example Worker 

In this step we create the worker function which is executed by each task.

1. Create the project directory to contain the worker under the PCS account.

   ` > mkdir -p ~/projects/example `


2. Create the worker script.

   ` > cd ~/projects/example `
   
   ` > emacs -nw exampleWorker.m `

   Add the following code to the worker script

        function TaskState = exampleWorker( InputParam )

          TaskState.u = InputParam.u + 1;
     
        end


   
## Prepare User Account to Launch Jobs

In order to execute jobs using the example job manager, a cluster user account must be configured.

1. Switch to the project account management directory

  ` > cd ~/acctm/proj `


2. Execute the project creation script.

  ` > ./cr_proj_dir /home/UN UN example `
 
   where UN is your username on the WCRL cluster, for example "vtalreja"


## Create example job file and execute

This step describes the steps to create and execute an example job.

1. Log in to the cluster using your credentials

   ` > ssh UN@wcrl.csee.wvu.edu `

   where UN is your username.


2. Create an example job file.

   ` > matlab `

At the MATLAB prompt, create data structures for the job and save

   ` >> JobParam.u = 1 `

   ` >> JobState.u_s = 0`

   ` >> save example_job.mat `

   ` >> exit `

3. Execute the job by moving it into the job input queue.

   ` > cp example_job.mat ~/Projects/example/JobIn `


4. Once the job is finished executing, it will appear in the job output queue.

   ` ~/Projects/example/JobOut`

    Open the completed job file in MATLAB and observe its contents.
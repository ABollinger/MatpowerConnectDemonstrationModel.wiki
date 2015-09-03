# Getting started with the MatpowerConnect extension and the Demonstration model

## Downloading the software: 
In getting started with the MatpowerConnect extension, readers should start by downloading and installing the following software:

1. MatpowerConnect demonstration model: downloadable from https://github.com/ABollinger/MatpowerConnectDemonstrationModel

1. Netlogo 5.x: downloadable from https://ccl.northwestern.edu/netlogo/

1. Matpower: downloadable from http://www.pserc.cornell.edu//matpower/ (the extension has been tested with Matpower version 4.0b4).

1. GNU Octave v3.6.1: downloadable from http://wiki.octave.org/Main_Page

1. Oracle Java: In case this is not already installed on your system, it can be downloaded from https://www.java.com/en/

## Configuring your installation: 
Two steps must be taken to allow the downloaded pieces of software to communicate with one another:

1. Place the downloaded _matpower<version-number>_ directory inside the _mfiles_ directory of the demonstration model.  The _mfiles _folder contains the Octave/Matlab code for running the power flow analysis.

1. If using Windows, add GNU Octave to your system path (_Start - Control panel - System - Advanced system settings - Environment variables - Path_)

## Understanding the demonstration model:
The MatpowerConnect demonstration model can be launched by double-clicking the **runMatpowerConnect-DemoModel1.bat** (Windows) or **runMatpowerConnect-DemoModel1.sh **(Linux) file.  This is a small script that starts the extension and opens Demonstration model 1 in Netlogo.  The code of the demonstration model uses sensible variable names and is heavily commented in order to facilitate understanding on the part of the user.  The interactions of the demonstration model with the MatpowerConnect extension are primarily defined in two places in the code of the demonstration model.  The first is via the **extensions[matpowerconnect]** tag at the top of the model code.  

The second is via the **matpowerconnect:octaverun **command, which is the key point of interaction between the Netlogo Model and Matpower. This command is preceded by an input variable and followed by an output variables, as can be seen in the **run-matpower **procedure of the demonstration model, specifically the line **set matpower-output-list matpowerconnect:octaverun matpower-input-list**.  This line of code passes the technical configuration of the power system (represented here by the variable **matpower-input-list**) to the extension and accepts back the calculated power flow values (represented by the variable **matpower-output-list**).  

The input variable to the extension takes the form of a Netlogo list containing three sublists.  These lists utilize the standard PTI Load Flow Data Format, described at http://www.ee.washington.edu/research/pstca/formats/pti.txt, for representing the technical composition of an electric power system.  The first of these sublists defines the properties of the buses in the electricity network, the second describes the properties of generators in the network, and the third describes the properties of power lines and transformers in the network.  

The output variable to the extension also takes the form of a Netlogo list containing two sublists.  The first sublist contains information about the calculated power flows across each of the lines in the defined network.  The second sublist contains information about the output of generators in the system.  The ordering of power flow and generator output data in the sublists of the output variable is identical to the ordering of these elements in the input variable.

## Creating your own model:
The MatpowerConnect extension is most easily used by copying the **power flow procedures** portion of the code -- containing the **set-generator-outputs**, **set-power-demand-of-buses**, **create-matpower-lists**, **create-final-matpower-list** and **run-matpower procedures** -- together with the appropriate variable declarations (e.g. buses-own, generators-own) to a new Netlogo model file.  This portion of the code manages the creation of the lists to pass to the extension and the extraction of results data.

In developing an initial model, users may find it easiest to start by instantiating and testing a network based on the IEEE Power System Test Cases (described above), the definitions for several of which can be found in the **case data** folder of the downloaded directory containing the demonstration model.  This data gives social simulation researchers a way to incorporate realistic power system structures into their models with limited prior knowledge of the technical aspects of power systems.  Code for loading the power system test cases into a model can be copied and pasted from the **setup-network **procedure of the demonstration model.  A description of these and other IEEE Power System Test Cases can be found at https://www.ee.washington.edu/research/pstca/.

The source files for the MatpowerConnect extension may be downloaded from https://github.com/ABollinger/MatpowerConnect.

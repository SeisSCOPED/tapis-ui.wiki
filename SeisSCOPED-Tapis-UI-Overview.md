Welcome to the tapis-ui wiki!

Here we will show you how to use the UI. 

# Getting Started

To get started using the UI, you must first go to the [website](https://seisscoped.org/tapis-ui/#/) and login. You must be registered under the scoped Tapis tenant to have access to the scoped UI. When you first enter the website, you should be prompted with the page below. Press the log in card and log in with your credentials.  

<img width="1840" alt="Screenshot 2024-04-18 at 11 43 31 AM" src="https://github.com/SeisSCOPED/tapis-ui/assets/111920176/d4a14165-4c67-454e-9b38-0c39a44e8ba6">

Once you've logged in, you should see the SCOPED dashboard. This dashboard contains bookmarks for you Systems, Files, Applications, and Jobs, along with relevant information. Clicking on any of these cards will take you to the relevant page. You can also access these pages using the toolbar on the left. 

<img width="1840" alt="Screenshot 2024-04-18 at 11 44 02 AM" src="https://github.com/SeisSCOPED/tapis-ui/assets/111920176/3b5239cf-86a3-492b-b02e-64027d8edbd2">

For instructions on how to use each API, go to the appropriate Section below:

## Systems

On the systems page you will see a list of all the systems visible to you, either your own or public systems. Note that you may not have execution credentials for each system, as this list shows all visible systems. Adding your credentials to system will be discussed in the Files section. The system toolbar at the top of the page provides the ability for users create, delete, and undelete a system.  

From the list of visible systems, if you click on a system you will see the details for that system, along with a systems detail toolbar that has buttons for you to share and unshare a system publicly and create a child system from the selected system. 

<img width="1840" alt="Screenshot 2024-04-18 at 11 42 22 AM" src="https://github.com/SeisSCOPED/tapis-ui/assets/111920176/1a2305d0-1639-4ad0-82da-eeea672b8c87">


## Files

On the Files page, you will see a list of all the files associated with every system visible to you.
<img width="1462" alt="image" src="https://github.com/SeisSCOPED/tapis-ui/assets/91847206/b487307a-8ce5-4bc9-89ed-e2339161a6eb">

If you do not have credentials to a specific system, an automatic prompt will appear when clicking on the system files folder.
<img width="1462" alt="image" src="https://github.com/SeisSCOPED/tapis-ui/assets/91847206/1633f540-a901-465b-8ced-9834939ccd48">

Following successful credential registration and assuming no other errors are encountered, refresh the page and you will be granted access to the files on that system.
<img width="1462" alt="image" src="https://github.com/SeisSCOPED/tapis-ui/assets/91847206/83876a84-9e53-42ea-ae91-3a57d98ec56f">

As shown above, the files page toolbar has many options for file management and file operations.

## Apps

On the Apps page, you will see a list of personal and public apps.
<img width="1462" alt="image" src="https://github.com/SeisSCOPED/tapis-ui/assets/91847206/f5abce8d-6339-44af-953a-579be499282d">

This interface facilitates the creation of job submissions for the designated application, where parameters can be added or changed as needed.
<img width="1462" alt="image" src="https://github.com/SeisSCOPED/tapis-ui/assets/91847206/ce829f0f-f17c-4d20-85b2-cfc76b701cd8">

There is also the option to create an app with the create app button in the apps toolbar.

## Jobs

On the Jobs page, you will see all jobs: queued, running, and completed.
<img width="1462" alt="image" src="https://github.com/SeisSCOPED/tapis-ui/assets/91847206/f5ecc28f-6b2f-41ba-b34f-9722400ba004">

The status of the job is shown next to the name of the job. A few of the different statuses: ``PENDING``, ``PROCESSING_INPUTS``, ``STAGING_INPUTS``, ``QUEUED``, ``RUNNING``, ``FINISHED``, ``FAILED``, etc.

Clicking on a job will also show you the job details, giving you information about a job.



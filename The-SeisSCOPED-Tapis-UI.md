Welcome to the tapis-ui wiki!

Here we will show you how to use the UI. 

## Getting Started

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
<img width="1440" alt="image" src="https://github.com/SeisSCOPED/tapis-ui/assets/91847206/de3de064-660e-4aa1-bfa9-f00b84d1192c">

If you do not have credentials to a specific system, an automatic prompt will appear when clicking on the system files folder.
(screenshot of adding credentials here)

Following successful credential registration and assuming no other errors are encountered, you will be granted access to the files on that system.
(screenshot of files of a system)

## Apps

On the Apps page, you will see a list of personal and public apps.
(screenshot of apps page)

This interface facilitates the creation of job submissions for the designated application, where parameters can be added or changed as needed.
(screenshot of an app being selected)

## Jobs

On the Jobs page, you will see all jobs: queued, running, and completed.
(jobs page screenshot)

The status of the job is shown next to the name of the job. A few of the different statuses: ``PENDING``, ``PROCESSING_INPUTS``, ``STAGING_INPUTS``, ``QUEUED``, ``RUNNING``, ``FINISHED``, ``FAILED``, etc.
With this configuration you will use environment inside Docker instead Python virtual environments.

We assuming that you have installed Development environment setup for osf.io according to article: https://github.com/providedh/osf.io/wiki/Development-environment-setup-on-Ubuntu-Linux

## Setting up Waterbitler project files

* In osf.io settings assumed that Waterbutler project directory is located next to osf.io project directory. Go to directory above osf.io project and clone waterbutler repository there:

      $ cd path/to/osf.io
      $ cd ..
      $ git clone https://github.com/providedh/waterbutler.git

## Preparing debug environment in PyCharm

* Install PyCharm Professional via snap:

      sudo snap install pycharm-professional --classic

* Run PyCharm and open waterbutler directory as a project.

  _NOTE: You'll need to wait some time for PyCharm to index files and update its project files._

* Prepare virtual environment:
  * Go to `File` → `Settings` → `Project: waterbutler` → `Project interpreter`
    * From `Project Interpreter` dropdown menu `select Show All...`
      * On the right side click `+`
        * On the left side select `Docker Compose`
        * In `Server` section click `New...`
          * In `Name` field enter _Docker_
          * Select `Unix socket`
          * Click `OK`
        * In `Configuration file(s)` seiction click _Browse_ icon
          * On the right side click `+`
            * Select `docker-compose.yml` and `docker-compose.oberride.yml` from osf.io project main directory
            * Click `OK`
          * Click `OK`
        * In `Service` section select `wb`
        * Click `OK`
      * Select newly added interpreter
      * Click `OK`
    * Click on folder icon in `Path mappings` section
      * On the right side click `+`
        * In `local Path` enter path to waterbutler project folder
        * In `Remote Path` enter `/code`
        * Click `OK`
      * Click `OK`

  _NOTE: PyCharm might take a few minutes to update skeletons_

* Add debug configuration:
  * In upper-right part of the PyCharm click `Add Configuration...`
    * Click `+` in top-left corner →  `Python Remote Debug`
    * In `Port` field enter `15000`
    * Click on folder icon in `Path mappings` section
      * On the right side click `+`
        * In `local Path` enter path to waterbutler project folder
        * In `Remote Path` enter `/code`
        * Click `OK`
      * Click `OK`

## Running Waterbutler from local code

* Make sure you have in file `docker-compose.override.yml` from osf.io project main directory uncommented section:

        wb:
          volumes:
            - ../waterbutler:/code
      
        wb_worker:
          volumes:
            - ../waterbutler:/code
      
        wb_requirements:
          volumes:
            - ../waterbutler:/code

* Go to osf.io project main directory:

      $ cd path/to/osf.io

* Run container configured to install various requirements for waterbutler:

      $ docker-compose up wb_requirements

Now osf.io will use waterbutler from your local code instead docker image.

## Debuging Waterbutler in PyCharm

* Make sure you have in file `.docker.compose.wb.env` from osf.io main directory uncommented line:

      REMOTE_DEBUG=192.168.168.167:15000

* Run debug in PyCharm

* Recreate Waterbutler container:

      $ docker-compose up -d --force-recreate wb

  Now you should see in Pycharm console that PyCharm is connected:

      Waiting for process connection...
      Connected to pydev debugger (build 191.7141.48)
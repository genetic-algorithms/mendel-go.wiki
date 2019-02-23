![mendel-go banner](https://github.com/genetic-algorithms/mendel-go/blob/master/docs/images/evolution1-cropped.jpeg)

# Mendel's Accountant Genetic Macroevolution Simulation

[Mendel](https://en.wikipedia.org/wiki/Gregor_Mendel)'s Accountant is a genetic mutation tracking program used to simulate and study macroevolution in a biologically realistic way.
It models genetic change over time by tracking each mutation that enters the simulated population from generation to generation
to the end of the simulation.
The software models each individual in the population, including their chromosomes, linkage blocks, and deleterious, favorable, and neutral mutations.
It supports several different models for mutation rate, mutation fitness distribution, selection, chromosome crossover, and population growth that are used in the
genetics field. The Mendel simulation also supports input parameters for many realistic genetic factors, including: reproduction rate, percentage of favorable,
deleterious and near-neutral mutations, fitness magnitude of mutations, selection noise, genome size, population size, and number of generations.
Mendel has been optimized to be able to simulate billions of mutations over 1000's of generations.

## Installing and Running Mendel

### Installing Mendel on RPM-Based Linux

Amazon Linux:

- Download the [latest rpm file](../releases/latest).
- Copy it to the system you want to run it on.
- `sudo yum install mendel-go-*.x86_64.rpm`
- This will put `mendel-go` in `/usr/local/bin/` (ensure that is in your path)

Support for systemd-based linux distros (Fedora, CentOS, RHEL) coming soon.

### Installing Mendel on Mac OS X

- Download the [latest pkg file](../releases/latest).
- Copy it to the system you want to run it on.
- To install it, either double-click on `mendel-go-*.pkg` in Finder, or run: `sudo installer -pkg mendel-go-*.pkg -target '/Volumes/Macintosh HD'`
- This will put `mendel-go` in `/usr/local/bin/` (ensure that is in your path)

### Installing Mendel on Debian-Based Linux

Debian, Ubuntu, etc.

This package can be created if there is interest. Add your +1 to this [issue](../issues/1)


### Running Mendel-go Via the Mendel Web Interface

There is a web interface for mendel-go that makes it easier to create/run jobs, and also enables you to visualization the output data. Download and install it from the [mendel-web-ui releases page](https://github.com/genetic-algorithms/mendel-web-ui/releases) for either Amazon Linux or Mac.

Once it is installed:
- Browse to http://0.0.0.0:8581/ (if installed locally)
- The first time you run the web interface:
  - In Finder, view `/var/log/mendel-web-ui/stdout.log` to see the initial/temporary admin password
  - Login to the Mendel UI using that admin password
  - Click on USERS and then the admin user to change the admin password to something you will remember
  - Then click on CREATE USER to create a user for yourself
  - Click on the person icon in the upper right, then Logout, then login with your user
- Click on NEW JOB to run your first job and view the results

### Running Mendel On a Server Without Mendel-web-ui

You can also run jobs on a system with only mendel-go installed, and then import the job output onto a system with mendel-web-ui to visualize the data:

- Copy the sample input file `/usr/local/share/mendel-go/mendel-short.ini` to a file like `~/my-mendel.ini`.
- Edit `~/my-mendel.ini` to have the input parameters you want for your run. (To see all of the possible input parameters and their descriptions, look at `/usr/local/share/mendel-go/mendel-defaults.ini`.)
- Run mendel-go with these flags: `mendel-go -f ~/my-mendel.ini -z`
- At the end of the run, it will produce a zip file. Copy this file to your laptop.
- Back on your laptop, browse to the system where mendel-web-ui is installed, e.g.: http://hostname:8581/
- Click on JOBS at the top and then IMPORT.
- In the file chooser, navigate to your zip file and double-click on it.
- This will cause a new job to be added to the top of the job list. Click on that job and then click PLOT at the bottom.
- Click on any of the plot links on the left see that plot.

## Problems, Questions, Feature Requests?

- If you run into a problem using mendel, or would like to request a new feature, [open an issue](../issues/new).
- If you have questions, our preferred method of discussion is our [GeneticEntropy Slack workspace](https://geneticentropy.slack.com). If you are on [slack](https://slack.com/) too, [open an issue](../issues/new) asking to be invited to our slack workspace. Otherwise just ask your question in an [issue](../issues/new).

## Developers Welcome!
If you would like to help improve mendel, first see [README.md](../) to build & test mendel from source, and then request to be invited to our slack workspace (see above).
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

Amazon Linux, Fedora, CentOS, RHEL:

- Download the [latest rpm.gz file](../releases/latest).
- Copy it to the system you want to run it on.
- `gunzip mendel-go-*.x86_64.rpm.gz`
- yum install mendel-go-*.x86_64.rpm

### Installing Mendel on Mac OS X

- Download the [latest pkg.zip file](../releases/latest).
- Copy it to the system you want to run it on.
- `unzip mendel-go-*.pkg.zip`
- To install it, either double-click on `mendel-go-*.pkg` in Finder, or run: `sudo installer -pkg mendel-go-*.pkg -target '/Volumes/Macintosh HD'`

### Installing Mendel on Debian-Based Linux

Debian, Ubuntu, etc.

This package can be created if there is interest. Add your +1 to this [issue](../issues/1)

### Running Mendel

Once Mendel is installed, for your first run, use the short case input file provided:

```
mendel-go -f /usr/local/share/mendel-go/mendel-short.ini
```

This will produce results data files in `test/output/short/`. To view the plots of the data files, see the next section.

### Viewing Mendel Plot Files

A data visualization component is being added to Mendel. When complete, it will be automatically installed and started when you install the mendel-go package. Check back here in a few weeks.

**In the mean time**, you can view the Mendel plot files using this process:

- [SPC](https://github.com/whbrewer/spc) is an open source platform for running scientific programs and visualization the output, and it supports Mendel. You can sign up for an account on the [public instance of SPC](http://ec2-52-43-51-28.us-west-2.compute.amazonaws.com:8580). Once there:
    - Click Sign Up, fill in the values (and remember them), and click Sign Up again.
    - Click the orange INSTALLED button, scroll down to `mendel_go` (not `mendel`), and ACTIVATE just below it.
    - Click on the APPS button at the top.
- At this point, you can run very small test runs (this public machine has very limited resources) by:
    - Click on `mendel_go` in the Activated list.
    - Fill in the desired input values. Do not set Population size greater than `1000` or Generations greater than `200`.
    - Click CONTINUE, then EXECUTE.
    - When the job is complete, click PLOT at the bottom to view the various plots.

## Problems, Questions, Feature Requests?

- If you run into a problem using mendel, or would like to request a new feature, [open an issue](../issues/new).
- If you have questions, our preferred method of discussion is our [GeneticEntropy Slack workspace](https://geneticentropy.slack.com). If you are on [slack](https://slack.com/) too, [open an issue](../issues/new) asking to be invited to our slack workspace. Otherwise just ask your question in an [issue](../issues/new).
- If you would like to help improve mendel, first see [README.md](../) to build & test mendel from source, and then request to be invited to our slack workspace (see above).
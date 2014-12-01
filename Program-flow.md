Program flow
============

The following lists are step-by-step descriptions of how *lensed* operates.

main
----

The `main` routine can be found in [lensed.c](../tree/master/src/lensed.c). It's purpose is to set up the program, run MultiNest and display the results.

The main routine involves the following steps:

-   [read input](#input)
-   read data
-   set up kernel
-   find posterior
-   output results


input
-----

The `input` routine can be found in [input.c](../tree/master/src/input.c). It parses all input given to *lensed* on the command line and through config files.

-   program options are parsed (e.g. `--verbose`)
-   arguments given in the form `--<option>=<value>` are given to the options parser [[input/options.c](../tree/master/src/input/options.c)]
    -   the name of the option is looked up in a table of known options
    -   the value of the option is parsed according to the type of option
    -   the option is marked as resolved
-   arguments without leading dash are read as input files [[input/ini.c](../tree/master/src/ini.c)]
    -   input files are read as `key = value` pairs and parsed depending on the current group
    -   if the group is `[options]`, items are given to the options parser (see above)
    -   if the group is `[objects]`, new objects (lenses and sources) are appended [[input/objects.c](../tree/master/src/input/objects.c)]
        -   a kernel is constructed to check whether the object is defined in the "kernel" folder
        -   the kernel is run to determine meta-data about the object (type, size of data structure, number of parameters)
        -   a second kernel is run to get the parameter definitions for the object
    - if the group is `[priors]`, a prior is added to an existing parameter
        -   the key of the form `<object>.<param>` is parsed to get the referenced object and parameter
        -   the value is parsed as a prior definition [[prior.c](../tree/master/src/prior.c)]
            - a prior definition is read as a list of strings `<arg0> <arg1> <arg2> ...`
            - the prior with name `<arg0>` is looked up in the table of known priors
            - the full list of parameters is passed to the prior's constructor
    -   if the group is `[labels]`, an output-friendly label is attached to a parameter
        -   the key of the form `<object>.<param>` is parsed to get the referenced object and parameter
        -   the value is copied into the label field of the parameter [[input/objects.c](../tree/master/src/input/objects.c)]
-   after all input has been read it is checked whether there are any unresolved options that must be given
    -   exceptions are made if lensed is running in a special mode (e.g. `--batch-header`)
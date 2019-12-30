This repo holds the content that is published at https://arches.readthedocs.io, the official location for Arches documentation.

## branch/release versioning

A separate branch is maintained for each minor release of Arches, from 2.1 to the current release. For more recent releases you will see branches for each micro release as well, but out-of-date minor release branches may not be maintained or published.

In Read the Docs, the branch with the highest version number will be used for the "stable" build ([arches.readthedocs.io/en/stable](https://arches.readthedocs.io/en/stable)), while the `master` branch will be used for the "latest" build ([arches.readthedocs.io/en/latest](https://arches.readthedocs.io/en/latest)). 

Any documentation for unreleased features should be committed to `master`. Any documentation updates for existing releases should be committed to the appropriate branch, and where applicable we use `git cherry-pick` to apply specific commits to `master` as well.

**Merging between version branches should never happen.**

## contributing

We welcome documentation contributions. Please begin by forking this repo. If you aren't in the GitHub loop, feel free to simply add an [Issue](https://github.com/archesproject/arches-docs/issues) to this repo describing the changes that you'd like to see.

To document new/unreleased features, make a branch off of `master`, commit your changes, and make a PR against `master`.

To update documentation for the current stable release, make a new branch from the highest numbered branch. Name it something like `<version>_<description of change>`, commit your changes, and then make a PR against the original branch. We can then `cherry-pick` those commits into `master` (or you can do so by branching from master, running `git cherry-pick <hash>`, and making a PR against `master`).
    
## make a local build

+ to install

  first create a python virtual environment. then:

      git clone https://github.com/<your name>/arches-docs
      cd arches-docs
      pip install -r requirements.txt
    
+ to build

      cd docs
      make html
    
+ to view, open `_build/html/index.html` in a browser

+ to build a non-master version, checkout the appropriate branch

      git fetch --all
      git checkout 4.1.1 origin/4.1.1
      make html
    
    you may want to delete the `_build` directory between builds of different versions, or if big changes have been made

## links within the docs

Use the `:ref:` directive to link to **any header anywhere in the docs**, doesn't matter what page it is on. Two examples:

* See [Arches Collector Workflow](https://arches.readthedocs.io/en/stable/using-arches-collector/#arches-collector-workflow) for more information.

        See :ref:`Arches Collector Workflow` for more information.

* See the [collector docs](https://arches.readthedocs.io/en/stable/using-arches-collector/#arches-collector-workflow) for more information.

        See the :ref:`collector docs <Arches Collector Workflow>` for more information.

In these examples there is a header (of any level) somewhere that is something like

    Arches Collector Workflow
    -------------------------

## images with links to themselves

If you want an image that is a hyperlink to the file itself, use a `figure` instead of an image. The figure is automatically turned into a link, **but only if the height attribute is set** (even though that attribute is not used otherwise).

    .. figure:: images/datamodel-arches-4.4.1-032119.svg
        :height: 100px
        :align: center

        Data model showing only Arches models.

Previously we had used

    .. image:: images/datamodel-full-4.4.1-032119.svg
        target: /_images/datamodel-full-4.4.1-032119.svg
    
and while this works on a local build, it doesn't work on RTD (ticket #120).

## resources

+ Arches code-base: https://github.com/archesproject/arches
+ Arches user forum: https://groups.google.com/forum/#!forum/archesproject
Getting started with code4hep
=============================


Getting the container
~~~~~~~~~~~~~~~~~~~~~

The ``c4h-full`` container image contains code4hep and all its dependencies,
installed with Spack. Pull it with podman:

.. code-block:: bash

   podman pull ghcr.io/code4hep/c4h-full:latest

or use it with apptainer:

.. code-block:: bash

   apptainer shell docker://ghcr.io/code4hep/c4h-full:latest

Alternatively, build the images yourself from the
`c4h-dist <https://github.com/code4hep/c4h-dist>`_ repository. Without access
to the binary build cache, this takes many hours.

.. code-block:: bash

   git clone https://github.com/code4hep/c4h-dist.git
   cd c4h-dist
   podman build --format docker -f Dockerfile.base -t c4h-base .
   podman build --format docker -f Dockerfile.full --build-arg BASE_IMAGE=c4h-base -t c4h-full .


Running the container
~~~~~~~~~~~~~~~~~~~~~

Replace ``<container_name>`` with a name of your choice:

.. code-block:: bash

   podman run -it --name <container_name> ghcr.io/code4hep/c4h-full:latest


Using the release
~~~~~~~~~~~~~~~~~

Inside the container, set up the run-time environment of the installed
code4hep:

.. code-block:: bash

   c4henv

Now ``cmsRun`` and the code4hep libraries and Python configuration are ready
for use. ``c4henv`` works in bash and in tcsh. (Activating the Spack environment
``code4hep_env`` alone does not set up this environment.)


Settings for development
~~~~~~~~~~~~~~~~~~~~~~~~

Once, tell the development commands your GitHub user name, so that they use your
forks of the repositories (this is the setting also used for CMSSW):

.. code-block:: bash

   git config --global user.github <github-user>

Optionally, let ``c4hinit`` install git pre-commit hooks that apply the project's
formatting (``c4hformat``) and clang-tidy fixes (``c4htidy``) to your changes
before each commit. If they change files, the commit is stopped, so that you can
review and stage the changes and commit again:

.. code-block:: bash

   git config --global c4h.formatHook true
   git config --global c4h.tidyHook true

These settings are read by ``c4hinit`` when it creates a development area.


Developing code4hep
~~~~~~~~~~~~~~~~~~~

``c4hinit`` creates a development area in which code4hep is built from your
sources, while all other packages are reused from the installed release. The
area is built with ``c4hbuild``:

.. code-block:: bash

   c4hinit <area> [--branch <branch>]
   cd <area>
   c4henv
   c4hbuild
   c4htest

The code4hep repository is cloned into ``<area>/Code4hep``: your fork (if you
have one) as ``origin``, and the code4hep repository as ``upstream``. Use
``--upstream-only`` to clone only the code4hep repository, and
``--pkg code4hep --pkg stitched`` to develop Stitched as well. After editing the
sources, rebuild incrementally and run the tests again; both commands work from
any directory after ``c4henv``:

.. code-block:: bash

   c4hbuild
   c4htest                  # or e.g. c4htest -s Code4hep/IO for one subpackage

Before committing, apply the project's formatting and clang-tidy fixes to the
files you changed (the continuous integration checks them; the pre-commit hooks
above do this automatically):

.. code-block:: bash

   c4hformat
   c4htidy

To debug, rebuild with debug symbols: ``c4hbuild --debug`` for the developed
packages, ``c4hbuild --debug-pkg <package>`` for others (e.g. ``root``; this
also rebuilds everything depending on it).

All commands list their options with ``--help``. See the
`c4h-common README <https://github.com/code4hep/c4h-common#readme>`_ for details,
and the `c4h-dist README <https://github.com/code4hep/c4h-dist#readme>`_ for
details on the images and the continuous integration.


General tips
~~~~~~~~~~~~

To leave the container simply use the command ``exit``.

To reenter the container run:

.. code-block:: bash

   podman start -ai <container_name>

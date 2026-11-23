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


Developing code4hep
~~~~~~~~~~~~~~~~~~~

``c4hinit`` creates a development area in which code4hep is built from your
sources, while all other packages are reused from the installed release:

.. code-block:: bash

   c4hinit <area> [--source <path> | --ref <git-ref>]
   cd <area>
   c4henv

Without ``--source``, the code4hep repository is cloned into
``<area>/Code4hep`` (at ``--ref``, default ``main``). After editing the
sources, rebuild incrementally and run the tests:

.. code-block:: bash

   spack -e . install
   ctest --test-dir build

See the `c4h-dist README <https://github.com/code4hep/c4h-dist#readme>`_ for
details on the images, the continuous integration, and the development areas.


General tips
~~~~~~~~~~~~

To leave the container simply use the command ``exit``.

To reenter the container run:

.. code-block:: bash

   podman start -ai <container_name>

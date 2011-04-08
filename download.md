The current release of Pyrseas is **0.1.0**.

You can download the source as a gzip-compressed tar archive from the [Python Package Index](http://pypi.python.org/pypi) (PyPI) or [PgFoundry](http://pgfoundry.org/). Or you can obtain the source by cloning the [Github](https://github.com/) repository.

### Requirements ###

Pyrseas provides tools for [PostgreSQL](http://www.postgresql.org), so obviously you need PostgreSQL to start with. Pyrseas has been tested with PG 8.4 and 9.0, but it probably also works against earlier releases, and we'll certainly keep up with future releases.  Please refer to section III, [Server Administration](http://www.postgresql.org/docs/current/interactive/admin.html) of the PostgreSQL documentation for details on installation, setup and the various Linux, Unix and Windows platforms supported.

You will also need [Python](http://www.python.org). Pyrseas has been tested with Python 2.6, but should also work with 2.5 and 2.7. It has not been ported to Python 3.x, but we hope to do that in the near term. On Linux, Python may already be part of your distribution or may be available as a package. For Windows and Mac OS please refer to the [Python download page](http://www.python.org/download/) for installers and instructions.

Pyrseas talks to the PostgreSQL databases via the [Psycopg2](http://initd.org/psycopg/) adapter. Pyrseas has been tested with psycopg2 2.2 and 2.4. Psycopg2 is available as a package on most Linux distributions and can also be downloaded or installed from PyPI. Please refer to the [Psycopg download page](http://initd.org/psycopg/download/) for more details.

> Note: If you install Pyrseas using <tt>pip</tt> and you have not already installed
> Psycopg2, e.g., when installing into a <tt>virtualenv</tt> environment created with
> <tt>--no-site-packages</tt>, you will have to have installed the PostgreSQL and
> Python development packages, and a C compiler, as <tt>pip</tt> will download and
> attempt to build and install psycopg2 before installing Pyrseas.

The <tt>dbtoyaml</tt> and <tt>yamltodb</tt> utilities depend on the [PyYAML](http://pyyaml.org/) library which can also be downloaded from PyPI.

### Source Code Install ###

Clone the Pyrseas source repository with one of the following commands:

`git clone git://github.com/jmafc/Pyrseas.git`

or

`git clone https://jmafc@github.com/jmafc/Pyrseas.git`

Then cd to the directory just created and install it as follows:

`python setup.py install`

If you want to install Pyrseas in a publicly accessible location on your machine, you'll want to use <tt>sudo</tt> to execute the command.

### Python Package Index ###

You can download a source tar archive from [http://pypi.python.org/pypi/Pyrseas](http://pypi.python.org/pypi/Pyrseas) and extract the sources with:

`tar xzf Pyrseas-0.1.0.tar.gz`

and then run the <tt>setup.py install</tt> command as shown under "Source Code Install" above.

You can also use <tt>pip</tt> to download and install from PyPI in one command:

`pip install Pyrseas`

This will take care of installing the required dependencies, i.e., setuptools, psycopg2 and PyYAML.

### PgFoundry ###

You can also download a source tar archive from [http://pgfoundry.org/frs/?group_id=1000567](http://pgfoundry.org/frs/?group_id=1000567), extract it with <tt>tar xzf</tt> and install it with <tt>setup.py install</tt> as shown above.
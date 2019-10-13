PROJ Incubation Checklist
==============================

Page to be filled in based on: [Project Graduation
Checklist](https://github.com/OSGeo/osgeo/blob/master/incubation/documents/graduation_checklist.pdf)

<!--- This is a template. Replace comment_here and link_to_... texts with your own responses. --->

Incubation Checklist
====================

Open
----

1. Open: projects are expected to function in an open and public manner
and include:
   * [x] Open source license (s): MIT License
   * [x] Open communication channels: Mailing list, Gitter
   * [x] Open decision making process: Decisions are taken based on mailing list communications. The Project Steering Commitee has final say.
2. Active and healthy community:
   * [x] The project should have a community of developers and users who
    actively collaborate and support each other in a healthy way.
     * The mailing list archive is filled with many examples of users and developers helping each other.

   * [x] Long term viability of the project is demonstrated by showing
     participation and direction from multiple developers, who come from
     multiple organisations.
     * PROJ has existed for 30+ years. The project has handful of core developers and as many occasional contributors. The developers are spread across almost as many organisations as there are developers attached to the project.

Copyright and License
---------------------

1. All project source code is available under an Open Source
license.
   * [x] [MIT](https://github.com/OSGeo/PROJ/blob/master/COPYING)

2. Project documentation is available under an open license.
   * [x] [User Manual](https://proj.org/index.html)
   * [x] [License of user Manual](https://github.com/OSGeo/PROJ/blob/master/COPYING)

3. The project code, documentation and data has been adequately
vetted to assure it is all properly licensed, and a copyright notice
included.
   * [x] [Provenance Review](https://github.com/OSGeo/PROJ/wiki/PROJ-Provenance-Review)

4. The project maintains a list of all copyright holders identified
in the Provenance Review Document.   
   * [x] See [Copyright Holders](https://github.com/OSGeo/PROJ/wiki/PROJ-Provenance-Review#copyright-holders)

5. All code contributors have agreed to abide by the project’s
license policy, and this agreement has been documented and archived.
   * [x] Contributors are assumed to agree with the [contributor guidelines](https://proj.org/community/contributing.html), particularly the legalese section which is implicitly accepted when contributing code to the project.

Process
-------

1. The project has code under configuration management:   
   * [x] GitHub: https://github.com/OSGeo/PROJ

2. The project uses an issue tracker and keeps the status of the
issue tracker up to date:   
   * [x] https://github.com/OSGeo/PROJ/issues

3. The project has documented its management processes:
   * [x] [https://proj.org/community/rfc/rfc-1.html](RFC1) 

Documentation
-------------

1. The project has user documentation
   * [x] Including sufficient detail to guide a new user through
     performing the core functionality provided by the application:
     * The PROJ documentation is found at the project website provided in the [Using PROJ section](https://proj.org/usage/index.html) and [Applications section](https://proj.org/apps/index.html).

2. The project has developer documentation:
   * [x] [Developers Documentation](https://proj.org/development/index.html)
   * [x] Including checkout and build instructions:
      * The documentation describes how to build the official releases from source code as part of the [installation section](https://proj.org/install.html#compilation-and-installation-from-source-code)
      * The project [README](https://github.com/OSGeo/PROJ/blob/master/README.md) details how to build PROJ from the git repository.
   * [x] Including commented code, ideally published for developer use.
      * Det [development section](https://proj.org/development/index.html) of the documentation includes commented examples of using the PROJ API. Additionally, many code examples can be found the test suite and the command line applications that are bundled with PROJ.
   * [x] Providing sufficient detail for an experience programmer to
    contribute patches or a new module in accordance with the project’s
    programming conventions.
      * General contributor guidelines are published [here](https://proj.org/community/contributing.html) and guidelines for code contributions are available [here](https://proj.org/community/code_contributions.html).

Release Procedure
-----------------

1. The project follows a defined release process:
   * [x] The release process is detailed in the [HOWTO-RELEASE document](https://github.com/OSGeo/PROJ/blob/master/HOWTO-RELEASE)
   * [x] Which includes execution of the testing process before releasing
    a stable release.
     * Every commit to the PROJ GitHub repository triggers a number of Continuous Integration tests across several services and operating systems. Releases are only prepared when all test targets pass. In addition to the CI systems the community tests release candidates before a final release, which increases the scope of the testing significantly.

2. The project follows a documented testing process.
   * [x] Tests are located in the [test](https://github.com/OSGeo/PROJ/tree/master/test) directory. Running the tests are generally run by issuing the ``make check`` or ``ctest`` commands (depending on the build system used).
   * [x] An example of a elaborate test run is found in the [Travis setup file](https://github.com/OSGeo/PROJ/blob/master/travis/install.sh)

3. Release and testing processes provide sufficient detail for an experienced programmer to follow.
   * [x] The complete release procedure is detailed in [HOWTO-RELEASE]([HOWTO-RELEASE document](https://github.com/OSGeo/PROJ/blob/master/HOWTO-RELEASE))

OSGeo Committees and Community
==============================

Board
-----

1. Provide a Project Officer as a contract point:
   * [x] Kristian Evers

Marketing
---------

1. Marketing artefacts have been created about the project in line
with the incubation criteria listed in the OSGeo Marketing Committee’s
Marketing Artefacts.
  * [x] [OSGeo Live](https://live.osgeo.org/en/overview/proj4_overview.html) - PROJ has been available through OSGeo live for a long time.
  * [x] Logo - Added to the docs

2. Ideally, stable version (s) of executable applications are
bundled with appropriate distributions.
    * [x] PROJ is available from a long list software distributions, including Debian, Ubuntu, RedHat, OpenSuse, Homebrew, Anaconda, OSGeo4W and many more.
    * [X] OSGeo Live - [PROJ is included in OSGeo live](https://live.osgeo.org/en/overview/overview.html#geospatial-libraries)

Projects
--------

Projects do not exist in isolation; and are expected to communicate
and collaborate on key issues.
 * The PROJ project regularly interact with C/C++ based projects from the OSGeo familiy (GDAL, QGIS, PostGIS, etc), package managers and various other downstream projects.


SAC
---

1. The following should be set up:
   * [x] osgeo.org/projects/projectname project page - https://www.osgeo.org/projects/proj4/
2. A project may optionally request SAC help to make use of:
   * [x] [projectname.osgeo.org sub-domain](http://proj.osgeo.org) - redirects to https://proj.org/ 
   * [ ] OSGeo issue tracker - [The project uses GitHub for tracking issues](https://github.com/OSGeo/PROJ/issues)
   * [x] [OSGeo mailing list](https://lists.osgeo.org/pipermail/proj/)
   * [ ] OSGeo svn or git - [The project uses GitHub to store the official git repository](https://github.com/OSGeo/PROJ/)
   * [x] [OSGeo download folder](http://download.osgeo.org/proj/)

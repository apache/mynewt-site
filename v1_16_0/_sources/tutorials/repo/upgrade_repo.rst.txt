Upgrade a repo
--------------

In order to upgrade a previously installed repository, the "newt
upgrade" command should be issued:

::

    $ newt upgrade

Newt upgrade will look at the desired version of each repository in
``project.yml`` (and the versions required by other repositories through
their ``repo.deps``), and compare it to the version currently checked
out in the ``repos`` directory. If these two differ, it will upgrade the
repository. Upgrade works not just for the dependency in
``project.yml``, but for all the sub-dependencies that they might have.

The following options are available:

-  ``-f``, ``--force`` -- force upgrade of the repositories to the latest
   state in ``project.yml``.
-  ``-a``, ``--ask`` -- prompt the user before upgrading any repository.
-  ``-i``, ``--ignore`` -- names of repositories to skip (separated by a
   comma, or by using the option multiple times).

You can also upgrade only selected repositories by passing their names,
e.g. ``newt upgrade apache-mynewt-core``.

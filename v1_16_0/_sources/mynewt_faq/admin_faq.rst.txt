Mynewt FAQ - Administrative
===========================

Here is a list of frequently asked questions about the project and administrative processes.

Administrative questions:
-------------------------

.. contents::
  :local:
  :depth: 1

How do I submit a bug?
^^^^^^^^^^^^^^^^^^^^^^

Bugs are tracked as GitHub issues in the repository the bug belongs to,
for example `mynewt-core <https://github.com/apache/mynewt-core/issues>`__,
`mynewt-nimble <https://github.com/apache/mynewt-nimble/issues>`__,
`mynewt-newt <https://github.com/apache/mynewt-newt/issues>`__ or
`mynewt-newtmgr <https://github.com/apache/mynewt-newtmgr/issues>`__.
You need a GitHub account to open an issue.

Open a new issue and label it as a "Bug". Fill in the bug description,
how it is triggered, and other details. Where possible, include a
self-contained reproduction case.

How do I request a feature?
^^^^^^^^^^^^^^^^^^^^^^^^^^^

Feature requests are also filed as GitHub issues in the relevant
repository, for example
`mynewt-core <https://github.com/apache/mynewt-core/issues>`__. Label
the issue as a "Feature" or "Enhancement" depending on the scope. Fill
in the feature description, benefits, and any other implementation
details. Note in the description whether you want to work on it
yourself.

If you plan to work on a larger feature, it is also a good idea to
announce it on the dev@mynewt.apache.org mailing list. Refer to the
issue in your pull request.

I am not on the committer list. How do I submit a patch?
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**You submit your proposed changes for your peers with committer status
to review and merge.**

The process to submit a Pull Request on github.com is described on the
`Confluence page for the
project <https://cwiki.apache.org/confluence/display/MYNEWT/Submitting+Pull+Requests>`__.

I am a committer in the project. Can I merge my own Pull Request into the git repository?
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Yes, but only if your Pull Request has been reviewed and approved by
another committer in Apache Mynewt. The process to merge a Pull Request
is described on the `Confluence page for the
project <https://cwiki.apache.org/confluence/display/MYNEWT/Merging+Pull+Requests>`__.

I would like to make some edits to the documentation. What do I do?
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

You submit your proposed changes for your peers with committer status
to review and merge.

Each Mynewt repository has its own set of related documentation in the docs/ folder. The
overall project documentation is in `mynewt-documentation <https://github.com/apache/mynewt-documentation>`__
on github.com.

Navigate to the file you wish to edit on github.com. All the technical
documentation is in reStructuredText files under the ``/docs`` directory. Click
on the pencil icon ("Edit the file in your fork of this project") and
start making changes.

Click the green "Propose file change" button. You will be directed to
the page where you can start a pull request from the branch that was
created for you. The branch is gets an automatic name ``patch-#`` where
# is a number. Click on the green "Compare & pull request" to open the
pull request.

In the comment for the pull request, include a description of the
changes you have made and why. Github will automatically notify everyone
on the notifications@mynewt.apache.org mailing list about the newly opened
pull requests. You can open a pull request even if you don't think the
code is ready for merging but want some discussion on the matter.

Upon receiving notification, one or more committers will review your
work, ask for edits or clarifications, and merge when your proposed
changes are ready.

If you want to withdraw the pull request simply go to your fork
``https://github.com/<your github username>/mynewt-documentation`` and click on
"branches". You should see your branch under "Your branches". Click on
the delete icon.

I would like to make some edits to the documentation but want to use an editor on my own laptop. What do I do?
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

You submit your proposed changes for your peers with committer status
to review and merge.

Go to the `documentation
mirror <https://github.com/apache/mynewt-documentation>`__ on github.com. You
need to create your own fork of the repo in github.com by clicking on
the "Fork" button on the top right. Clone the forked repository into
your laptop (using ``git clone`` from a terminal or using the download
buttons on the github page)and create a local branch for the edits and
switching to it (using ``git checkout -b <new-branchname>`` or GitHub
Desktop).

Make your changes using the editor of your choice. Push that branch to
your fork on github. Then submit a pull request from that branch on your
github fork.

The review and merge process is the same as other pull requests
described for earlier questions.

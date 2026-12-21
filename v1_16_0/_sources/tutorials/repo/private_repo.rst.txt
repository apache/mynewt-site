Accessing a private repository
------------------------------

To access a private repository, newt needs to be configured with a
login and a password for the user. Instead of the account password you
can (and usually should) use a personal access token as the password.

**NOTE:** To create a github access token, see
https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens

The password can be specified directly with the ``password`` field, or
read from an environment variable named by the ``password_env`` field.
There are two ways to specify this information, as shown below.

1. project.yml (probably world-readable and therefore not secure):

.. code-block:: console
    :emphasize-lines: 6,7

    repository.my-private-repo:
        type: github
        vers: 0-dev
        user: owner-of-repo
        repo: repo-name
        login: githublogin
        password_env: GITHUB_TOKEN

2. $HOME/.newt/repos.yml

.. code-block:: console
    :emphasize-lines: 2,3

    repository.my-private-repo:
        login: githublogin
        password: '8ab6433f8971b05c2a9c3341533e8ddb754e404e'

If both the project.yml file and the private repos.yml file specify
security credentials, newt uses the project.yml settings.

The credentials are used both for downloading the ``repository.yml``
file and for cloning the repository.

CKAN: The Open Source Data Portal Software
==========================================

.. image:: https://img.shields.io/badge/license-AGPL-blue.svg?style=flat
    :target: https://opensource.org/licenses/AGPL-3.0
    :alt: License

.. image:: https://img.shields.io/badge/docs-latest-brightgreen.svg?style=flat
    :target: https://docs.ckan.org
    :alt: Documentation
.. image:: https://img.shields.io/badge/support-StackOverflow-yellowgreen.svg?style=flat
    :target: https://stackoverflow.com/questions/tagged/ckan
    :alt: Support on StackOverflow

.. image:: https://github.com/ckan/ckan/actions/workflows/test.yml/badge.svg
    :target: https://github.com/ckan/ckan/actions/workflows/test.yml
    :alt: GitHub Actions Build Status

.. image:: https://codecov.io/github/ckan/ckan/graph/badge.svg?token=aXdmn98Yu2
 :target: https://codecov.io/github/ckan/ckan

.. image:: https://badges.gitter.im/gitterHQ/gitter.svg
    :target: https://gitter.im/ckan/chat
    :alt: Chat on Gitter

**CKAN is the world’s leading open-source data portal platform**.
CKAN makes it easy to publish, share and work with data. It's a data management
system that provides a powerful platform for cataloging, storing and accessing
datasets with a rich front-end, full API (for both data and catalog), visualization
tools and more. Read more at `ckan.org <https://ckan.org/>`_.


Installation
------------

To run it locally you need PostgreSQL (``apt install postgresql``, or Docker) and
`uv <https://docs.astral.sh/uv/>`_::

    git clone https://github.com/parripollo/ckanito.git && cd ckanito
    uv sync
    uv run ckan dev sql | sudo -u postgres psql   # once: roles and databases
    uv run ckan dev                               # http://localhost:5000

PostgreSQL can be the one installed on your machine, as above, or a
container, with no ``sudo`` and without touching the local one. Give the
container its own port and set ``PGPORT``::

    docker run -d --name ckan-db -e POSTGRES_PASSWORD=pass -p 127.0.0.1:8013:5432 postgres:18
    export PGPORT=8013                            # in every new terminal
    uv run ckan dev sql | docker exec -i ckan-db psql -U postgres   # once, when it is up
    uv run ckan dev

``docker stop ckan-db`` stops the database and ``docker start ckan-db``
brings it back with its data.

``ckan dev`` writes ``ckan.ini``, runs the migrations, creates the first
sysadmin and starts the server. The sysadmin is ``admin`` and its password
is printed once; later, ``uv run ckan user setpass admin`` sets a new one
and ``uv run ckan user token add admin dev`` gives you an API token. Run
``ckan dev`` again after every ``git pull``.

The tests use two more databases, ``ckan_test`` and ``datastore_test``
(from ``test-core.ini``), created the same way::

    uv run ckan dev sql test-core.ini | sudo -u postgres psql   # once
    uv run pytest ckan/tests/cli                                # one directory, seconds
    uv run pytest                                               # everything, ~15 minutes

See the `CKAN Documentation <https://docs.ckan.org>`_ for the full
installation instructions.


Support
-------
If you need help with CKAN or want to ask a question, use either the
`ckan-dev`_ mailing list, the `CKAN chat on Gitter`_, or the `CKAN tag on Stack Overflow`_ (try
searching the Stack Overflow and ckan-dev `archives`_ for an answer to your
question first).

If you've found a bug in CKAN, open a new issue on CKAN's `GitHub Issues`_ (try
searching first to see if there's already an issue for your bug).

If you find a potential security vulnerability please email security@ckan.org,
rather than creating a public issue on GitHub.

.. _CKAN tag on Stack Overflow: http://stackoverflow.com/questions/tagged/ckan
.. _archives: https://groups.google.com/a/ckan.org/g/ckan-dev
.. _GitHub Issues: https://github.com/ckan/ckan/issues
.. _CKAN chat on Gitter: https://gitter.im/ckan/chat


Contributing to CKAN
--------------------

For contributing to CKAN or its documentation, see
`CONTRIBUTING <https://github.com/ckan/ckan/blob/master/CONTRIBUTING.md>`_.

Mailing List
~~~~~~~~~~~~

Subscribe to the `ckan-dev`_ mailing list to receive news about upcoming releases and
future plans as well as questions and discussions about CKAN development, deployment, etc.

Community Chat
~~~~~~~~~~~~~~

If you want to talk about CKAN development, say hi to the CKAN developers and members of
the CKAN community on the public `CKAN chat on Gitter`_. Gitter is free and open-source, and
you can sign in using your GitHub, GitLab, or X (formerly known as Twitter) account.

The logs for the old `#ckan`_ IRC channel (2014 to 2018) can be found here:
https://github.com/ckan/irc-logs.

Wiki
~~~~

If you've figured out how to do something with CKAN and want to document it for
others, make a new page on the `CKAN wiki`_ and tell us about it on the
ckan-dev mailing list or on Gitter.

.. _ckan-dev: https://groups.google.com/a/ckan.org/forum/#!forum/ckan-dev
.. _#ckan: http://webchat.freenode.net/?channels=ckan
.. _CKAN Wiki: https://github.com/ckan/ckan/wiki
.. _CKAN chat on Gitter: https://gitter.im/ckan/chat


Copying and License
-------------------

This material is copyright (c) 2006-2023 Open Knowledge Foundation and contributors.

It is open and licensed under the GNU Affero General Public License (AGPL) v3.0
whose full text may be found at:

http://www.fsf.org/licensing/licenses/agpl-3.0.html

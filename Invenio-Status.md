# Invenio Status
This page is a dashboard on the current build status from Travis and Coveralls of all the modules INSPIRE is using.

#!/usr/bin/env python
# -*- coding: utf-8 -*-

"""Utility script to build the Invenio Status Dashboard."""

from __future__ import print_function

import sys


PACKAGE_TPL = '[{repo}](https://github.com/{org}/{repo})'

BUILD_STATUS_TPL = (
    '[![Build Status](https://travis-ci.org/{org}/{repo}.svg?branch=master)]'
    '(https://travis-ci.org/{org}/{repo})'
)

COVERAGE_TPL = (
    '[![Coverage Status](https://coveralls.io/repos/{org}/{repo}/badge.svg?'
    'branch=master&service=github)](https://coveralls.io/github/{org}/{repo}?'
    'branch=master)'
)

TABLE_LINE_TPL = '| {package} | {build_status} | {coverage} |'


def format_table_line(repo, org='inveniosoftware'):
    """Format a single line of the table."""
    package = PACKAGE_TPL.format(org=org, repo=repo)
    build_status = BUILD_STATUS_TPL.format(org=org, repo=repo)
    coverage = COVERAGE_TPL.format(org=org, repo=repo)

    print(
        TABLE_LINE_TPL.format(
            package=package,
            build_status=build_status,
            coverage=coverage
        )
    )


if __name__ == '__main__':
    if len(sys.argv) != 2:
        print(
            'Usage: $ python {script} file'.format(
                script=sys.argv[0]
            ), file=sys.stderr
        )
        sys.exit()

    print('| Package | Build Status | Coverage |')
    print('| ------- | ------------ | -------- |')
    with open(sys.argv[1], 'r') as input_file:
        for line in input_file:
            format_table_line(line.strip())

| [invenio-testing](https://github.com/inveniosoftware/invenio-testing) | [![Build Status](https://travis-ci.org/inveniosoftware/invenio-testing.svg?branch=master)](https://travis-ci.org/inveniosoftware/invenio-testing) | [![Coverage Status](https://coveralls.io/repos/inveniosoftware/invenio-testing/badge.svg?branch=master&service=github)](https://coveralls.io/githubinveniosoftware/invenio-testing?branch=master) |
| [invenio-upgrader](https://github.com/inveniosoftware/invenio-upgrader) | [![Build Status](https://travis-ci.org/inveniosoftware/invenio-upgrader.svg?branch=master)](https://travis-ci.org/inveniosoftware/invenio-upgrader) | [![Coverage Status](https://coveralls.io/repos/inveniosoftware/invenio-upgrader/badge.svg?branch=master&service=github)](https://coveralls.io/githubinveniosoftware/invenio-upgrader?branch=master) |
| [invenio-utils](https://github.com/inveniosoftware/invenio-utils) | [![Build Status](https://travis-ci.org/inveniosoftware/invenio-utils.svg?branch=master)](https://travis-ci.org/inveniosoftware/invenio-utils) | [![Coverage Status](https://coveralls.io/repos/inveniosoftware/invenio-utils/badge.svg?branch=master&service=github)](https://coveralls.io/githubinveniosoftware/invenio-utils?branch=master) |
| [invenio-webhooks](https://github.com/inveniosoftware/invenio-webhooks) | [![Build Status](https://travis-ci.org/inveniosoftware/invenio-webhooks.svg?branch=master)](https://travis-ci.org/inveniosoftware/invenio-webhooks) | [![Coverage Status](https://coveralls.io/repos/inveniosoftware/invenio-webhooks/badge.svg?branch=master&service=github)](https://coveralls.io/githubinveniosoftware/invenio-webhooks?branch=master) |
| [invenio-workflows](https://github.com/inveniosoftware/invenio-workflows) | [![Build Status](https://travis-ci.org/inveniosoftware/invenio-workflows.svg?branch=master)](https://travis-ci.org/inveniosoftware/invenio-workflows) | [![Coverage Status](https://coveralls.io/repos/inveniosoftware/invenio-workflows/badge.svg?branch=master&service=github)](https://coveralls.io/githubinveniosoftware/invenio-workflows?branch=master) |
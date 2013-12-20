

# Functional Test

The KBPlus functional test relies upon selenium and the firefox driver. It also requires an administrative "admin" user with the password "admin". This can be configured in ~/.grails/demo-config.groovy. Bear in mind that the functional test starts every run with an empty database. Using the config file to set up the initial test user is an ideal way of getting a repeatable environment. The following stanza will add the test user:

    sysusers = [
      [
        name:'admin',
        pass:'admin',
        display:'Admin',
        email:'admin@localhost',
        roles: [ 'ROLE_USER', 'ROLE_ADMIN']
      ]
    ]

Functional tests are run with the command

    grails test-app functional:


